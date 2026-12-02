import math
import random
import pygame

WIDTH, HEIGHT = 900, 1000
FPS = 60

CYCLE_SECONDS = 18.0
STEM_GROW_END = 0.32
BLOOM_START = 0.30
WILT_START = 0.78

BACKGROUND_TOP = (14, 18, 34)
BACKGROUND_BOTTOM = (4, 5, 12)

# Rampas de color: (base junto al centro, mitad, punta del petalo)
PETAL_RAMP = ((126, 20, 52), (216, 62, 98), (255, 172, 190))
WILT_RAMP = ((88, 56, 38), (140, 96, 64), (186, 146, 108))
LEAF_RAMP = ((26, 74, 44), (54, 120, 62), (104, 176, 92))
LEAF_DRY_RAMP = ((66, 64, 34), (120, 104, 52), (168, 148, 84))

STEM_DARK = (28, 74, 40)
STEM_LIGHT = (110, 182, 96)
CENTER_EDGE = (198, 138, 58)
CENTER_DARK = (84, 40, 16)

# (cantidad de petalos, radio, ancho, alto, desfase angular)
PETAL_RINGS = (
    (24, 86, 36, 108, 0.0),
    (28, 58, 31, 88, 0.5),
    (30, 30, 27, 72, 0.25),
)

DROOP_STEPS = 5
BRIGHTNESS = (0.85, 1.0, 1.12)

_petal_cache = {}
_shadow_cache = {}
_scale_cache = {}
_petals = []
_prepared = False
LEAF_GREEN = None
LEAF_DRY = None
CENTER_SEEDS = []


def clamp(value, low=0.0, high=1.0):
    return max(low, min(high, value))


def smooth(life, start, duration=0.2):
    """0 antes de 'start', sube suavemente y llega a 1 al pasar 'duration'."""
    return clamp((life - start) / duration)


def ease(value):
    value = clamp(value)
    return value * value * (3.0 - 2.0 * value)


def mix(color_a, color_b, amount):
    amount = clamp(amount)
    return tuple(int(a + (b - a) * amount) for a, b in zip(color_a, color_b))


def silhouette(v, leaf=False):
    """Ancho del petalo (o hoja) en cada punto: 0 en la base, 1 en el centro."""
    if v <= 0.0 or v >= 1.0:
        return 0.0
    if leaf:
        return math.sin(math.pi * v) ** 0.9
    return (math.sin(math.pi * v) ** 0.42) * (0.42 + 0.58 * v)


def build_organic_sprite(width, height, ramp, brightness=1.0, leaf=False):
    """Dibuja un petalo (u hoja) pixel a pixel con degradado, luz y borde suave."""
    surf = pygame.Surface((width, height), pygame.SRCALPHA)
    surf.fill((0, 0, 0, 0))

    cx = (width - 1) / 2.0
    half = width / 2.0
    base, mid, tip = ramp

    for y in range(height):
        v = 1.0 - y / (height - 1.0)   # 0 = base (abajo), 1 = punta (arriba)
        hw = silhouette(v, leaf) * half
        if hw < 0.4:
            continue

        if v < 0.55:
            col = mix(base, mid, v / 0.55)
        else:
            col = mix(mid, tip, (v - 0.55) / 0.45)

        sheen_row = math.sin(math.pi * v) ** 1.5

        for x in range(width):
            distance = abs(x - cx)
            if distance > hw + 0.8:
                continue

            u = (x - cx) / hw
            shade = 0.74 + 0.26 * (1.0 - abs(u))          # bordes mas oscuros
            sheen = 0.22 * max(0.0, 1.0 - abs(u + 0.30) * 2.0) * sheen_row
            grain = 0.985 + 0.03 * ((x * 7 + y * 13) % 5) / 4.0

            factor = brightness * shade * grain + sheen
            alpha = int(clamp((hw + 0.7 - distance) * 255.0, 0.0, 255.0))
            surf.set_at((x, y), (
                min(255, int(col[0] * factor)),
                min(255, int(col[1] * factor)),
                min(255, int(col[2] * factor)),
                alpha,
            ))

    if leaf:
        vein = mix(ramp[1], (255, 255, 230), 0.32)
        pygame.draw.line(surf, (*vein, 120), (int(cx), int(height * 0.97)),
                         (int(cx), int(height * 0.05)), 1)
        for k in (0.25, 0.42, 0.60, 0.78):
            yy = height * (1.0 - k)
            span = silhouette(k, True) * half * 0.78
            pygame.draw.line(surf, (*vein, 68), (int(cx), int(yy)),
                             (int(cx - span), int(yy - height * 0.09)), 1)
            pygame.draw.line(surf, (*vein, 68), (int(cx), int(yy)),
                             (int(cx + span), int(yy - height * 0.09)), 1)
    else:
        vein = mix(ramp[0], (30, 6, 14), 0.35)
        for k in (-0.35, 0.0, 0.35):
            pygame.draw.line(surf, (*vein, 30),
                             (int(cx + k * width * 0.55), int(height * 0.88)),
                             (int(cx + k * width * 0.16), int(height * 0.12)), 1)

    return surf


def petal_sprite(ring, droop, bright_index):
    step = int(round(clamp(droop) * DROOP_STEPS))
    key = (ring, step, bright_index)
    cached = _petal_cache.get(key)
    if cached is not None:
        return cached

    _, _, width, height, _ = PETAL_RINGS[ring]
    ramp = tuple(mix(a, b, step / DROOP_STEPS) for a, b in zip(PETAL_RAMP, WILT_RAMP))
    sprite = build_organic_sprite(width, height, ramp, BRIGHTNESS[bright_index])
    _petal_cache[key] = sprite
    return sprite


def petal_shadow(ring):
    cached = _shadow_cache.get(ring)
    if cached is not None:
        return cached

    shadow = petal_sprite(ring, 0.0, 1).copy()
    shadow.fill((70, 22, 34, 255), special_flags=pygame.BLEND_RGBA_MULT)
    _shadow_cache[ring] = shadow
    return shadow


def scale_sprite(sprite, key, scale):
    if abs(scale - 1.0) < 0.02:
        return sprite
    quantized = max(1, int(round(scale * 20))) / 20.0
    cache_key = (key, quantized)
    cached = _scale_cache.get(cache_key)
    if cached is None:
        size = (max(1, int(sprite.get_width() * quantized)),
                max(1, int(sprite.get_height() * quantized)))
        cached = pygame.transform.smoothscale(sprite, size)
        _scale_cache[cache_key] = cached
    return cached


class Petal:
    __slots__ = ("ring", "angle", "radius_jitter", "bright", "tilt", "phase")

    def __init__(self, ring, angle, radius_jitter, bright, tilt, phase):
        self.ring = ring
        self.angle = angle
        self.radius_jitter = radius_jitter
        self.bright = bright
        self.tilt = tilt
        self.phase = phase


def build_petals():
    global _petals
    if _petals:
        return

    rng = random.Random(21)
    petals = []
    for ring, (count, _radius, _w, _h, offset) in enumerate(PETAL_RINGS):
        for i in range(count):
            angle = math.tau * i / count + offset + rng.uniform(-0.05, 0.05)
            # luz desde arriba-izquierda y centro mas oscuro (profundidad)
            lit = 0.5 - 0.5 * math.cos(angle + 0.6)
            score = 0.92 + 0.13 * lit - 0.05 * ring + rng.uniform(-0.03, 0.03)
            bright = 0 if score < 0.95 else (2 if score > 1.05 else 1)
            petals.append(Petal(
                ring,
                angle,
                rng.uniform(0.96, 1.04),
                bright,
                rng.uniform(-6.0, 6.0),
                rng.uniform(0.0, math.tau),
            ))
    _petals.extend(petals)


def build_center_seeds():
    if CENTER_SEEDS:
        return
    golden_angle = math.pi * (3.0 - math.sqrt(5.0))
    total = 120
    for i in range(total):
        radius = math.sqrt((i + 0.5) / total)
        angle = i * golden_angle
        CENTER_SEEDS.append((math.cos(angle) * radius, math.sin(angle) * radius, radius))


def prepare():
    global _prepared, LEAF_GREEN, LEAF_DRY
    if _prepared:
        return

    build_petals()
    build_center_seeds()
    for step in range(DROOP_STEPS + 1):
        for ring in range(len(PETAL_RINGS)):
            for bright in range(len(BRIGHTNESS)):
                petal_sprite(ring, step / DROOP_STEPS, bright)
    for ring in range(len(PETAL_RINGS)):
        petal_shadow(ring)

    LEAF_GREEN = build_organic_sprite(46, 150, LEAF_RAMP, leaf=True)
    LEAF_DRY = build_organic_sprite(46, 150, LEAF_DRY_RAMP, leaf=True)
    _prepared = True


def build_background():
    surface = pygame.Surface((WIDTH, HEIGHT))
    for y in range(HEIGHT):
        surface.fill(mix(BACKGROUND_TOP, BACKGROUND_BOTTOM, y / (HEIGHT - 1)),
                     (0, y, WIDTH, 1))

    rng = random.Random(5)
    bokeh = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
    for _ in range(14):
        radius = rng.randint(26, 90)
        x = rng.randint(0, WIDTH)
        y = rng.randint(0, int(HEIGHT * 0.8))
        pygame.draw.circle(bokeh, (150, 180, 255, rng.randint(6, 16)), (x, y), radius)
    bokeh = pygame.transform.smoothscale(bokeh, (WIDTH // 4, HEIGHT // 4))
    bokeh = pygame.transform.smoothscale(bokeh, (WIDTH, HEIGHT))
    surface.blit(bokeh, (0, 0))

    shade = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
    for i in range(120):
        alpha = int(70 * (1.0 - i / 120.0) ** 2)
        shade.fill((0, 0, 0, alpha), (0, i, WIDTH, 1))
        shade.fill((0, 0, 0, alpha), (0, HEIGHT - 1 - i, WIDTH, 1))
        shade.fill((0, 0, 0, alpha), (i, 0, 1, HEIGHT))
        shade.fill((0, 0, 0, alpha), (WIDTH - 1 - i, 0, 1, HEIGHT))
    surface.blit(shade, (0, 0))
    return surface


def build_stem(t, grow, droop):
    base_x = WIDTH / 2
    base_y = HEIGHT + 30
    reach = HEIGHT * 0.54 * grow
    top_x = base_x + math.sin(t * 0.9) * 26 * grow + droop * 54
    top_y = base_y - reach * (1.0 - 0.10 * droop)

    points = []
    steps = 44
    for i in range(steps + 1):
        u = i / steps
        x = base_x + (top_x - base_x) * (u ** 1.15)
        x += math.sin(u * math.pi * 1.7 + t * 1.1) * 22 * u * grow
        points.append((x, base_y + (top_y - base_y) * u))
    return points


def stem_top(t, life):
    grow = ease(smooth(life, 0.0, STEM_GROW_END))
    droop = smooth(life, WILT_START, 0.22)
    return build_stem(t, grow, droop)[-1]


def draw_stem(surface, stem, grow, droop):
    n = len(stem)
    for i in range(n - 1):
        u = i / (n - 1)
        width = 11 - 7 * u
        color = mix(STEM_DARK, (44, 104, 56), 0.2 + 0.5 * (1 - u))
        pygame.draw.line(surface, color, stem[i], stem[i + 1], max(2, int(width)))

    for i in range(0, n - 2, 2):
        u = i / (n - 1)
        width = max(1, int((11 - 7 * u) * 0.30))
        offset = max(1.0, (11 - 7 * u) * 0.22)
        x1, y1 = stem[i]
        x2, y2 = stem[i + 2]
        pygame.draw.line(surface, STEM_LIGHT, (x1 - offset, y1), (x2 - offset, y2), width)

    if grow > 0.35:
        for k, u in enumerate((0.24, 0.42, 0.59)):
            x, y = stem[int(u * (n - 1))]
            side = 1 if k % 2 == 0 else -1
            size = 11 - 3 * u
            pygame.draw.polygon(surface, mix(STEM_DARK, (18, 40, 24), 0.4), [
                (x, y),
                (x + side * size, y - size * 0.55),
                (x + side * size * 0.25, y + size * 0.35),
            ])


def draw_leaf(surface, x, y, angle, scale, wilt):
    width = max(2, int(LEAF_GREEN.get_width() * scale))
    height = max(2, int(LEAF_GREEN.get_height() * scale))

    green = pygame.transform.smoothscale(LEAF_GREEN, (width, height))
    green = pygame.transform.rotate(green, angle)
    surface.blit(green, green.get_rect(center=(x, y)))

    if wilt > 0.01:
        dry = pygame.transform.smoothscale(LEAF_DRY, (width, height))
        dry.set_alpha(int(255 * clamp(wilt)))
        dry = pygame.transform.rotate(dry, angle)
        surface.blit(dry, dry.get_rect(center=(x, y)))


def draw_flower(surface, center, life, t, droop):
    cx, cy = center

    opening_all = ease(smooth(life, BLOOM_START, 0.28))
    if opening_all <= 0.01:
        return

    # fondo interior: tapa el tallo que se veria entre petalo y petalo
    pygame.draw.circle(surface, mix(CENTER_DARK, PETAL_RAMP[0], 0.55),
                       (int(cx), int(cy)), int(30 * (0.55 + 0.45 * opening_all)))

    for petal in _petals:
        count, radius, _w, _h, _offset = PETAL_RINGS[petal.ring]
        opening = ease(smooth(life, BLOOM_START + petal.ring * 0.035, 0.22))
        if opening <= 0.01:
            continue

        angle = petal.angle + t * 0.03
        rad = radius * (0.45 + 0.55 * opening) * petal.radius_jitter
        rad += math.sin(t * 1.4 + petal.phase) * 0.8

        px = cx + math.cos(angle) * rad
        py = cy + math.sin(angle) * rad
        py += droop * (10 + petal.ring * 5)
        rotation = -math.degrees(angle) - 90 + petal.tilt + droop * (20 - petal.ring * 4)

        scale = (0.38 + 0.62 * opening) * (1.0 - 0.08 * droop)

        step = int(round(clamp(droop) * DROOP_STEPS))
        shadow = scale_sprite(petal_shadow(petal.ring), ("shadow", petal.ring), scale)
        shadow = pygame.transform.rotate(shadow, rotation)
        surface.blit(shadow, shadow.get_rect(center=(px + 3, py + 5)))

        sprite = petal_sprite(petal.ring, droop, petal.bright)
        sprite = scale_sprite(sprite, ("petal", petal.ring, step, petal.bright), scale)
        sprite = pygame.transform.rotate(sprite, rotation)
        surface.blit(sprite, sprite.get_rect(center=(px, py)))

    draw_center(surface, center, life, t, droop)


def draw_center(surface, center, life, t, droop):
    cx, cy = center
    opening = ease(smooth(life, BLOOM_START + 0.08, 0.22))
    if opening <= 0.01:
        return

    radius = 30 * (0.5 + 0.5 * opening) * (1.0 - 0.15 * droop)
    steps = 22
    for i in range(steps, 0, -1):
        rr = radius * i / steps
        color = mix(CENTER_DARK, CENTER_EDGE, (i / steps) ** 1.3)
        pygame.draw.circle(surface, color, (int(cx), int(cy)), max(1, int(rr)))

    for dx, dy, rn in CENTER_SEEDS:
        px = cx + dx * radius
        py = cy + dy * radius
        dot_color = mix((104, 56, 22), (226, 170, 86), rn)
        pygame.draw.circle(surface, dot_color, (int(px), int(py)), max(1, int(2.4 - 1.1 * rn)))
        pygame.draw.circle(surface, (255, 232, 168), (int(px - 0.8), int(py - 0.8)), 1)


def draw_bud(surface, center, life):
    """Capullo verde con la punta rosada antes de que la flor se abra."""
    show = smooth(life, 0.14, 0.10) * (1.0 - smooth(life, BLOOM_START, 0.08))
    if show <= 0.02:
        return

    x, y = center
    size = 11 * show
    pygame.draw.ellipse(surface, STEM_LIGHT,
                        pygame.Rect(int(x - size * 0.8), int(y - size * 1.5),
                                    int(size * 1.6), int(size * 2.0)))
    pygame.draw.ellipse(surface, mix(PETAL_RAMP[0], PETAL_RAMP[1], 0.45),
                        pygame.Rect(int(x - size * 0.55), int(y - size * 1.85),
                                    int(size * 1.1), int(size * 1.35)))


def draw_scene(surface, background, life, t):
    prepare()
    surface.blit(background, (0, 0))

    grow = ease(smooth(life, 0.0, STEM_GROW_END))
    droop = smooth(life, WILT_START, 0.22)
    if grow <= 0.02:
        return

    stem = build_stem(t, grow, droop)
    draw_stem(surface, stem, grow, droop)

    if grow > 0.45:
        for u, side in ((0.40, 1), (0.58, -1)):
            leaf_grow = ease(smooth(life, 0.18 + u * 0.15, 0.12))
            if leaf_grow <= 0.02:
                continue
            lx, ly = stem[int(u * (len(stem) - 1))]
            draw_leaf(surface, lx + side * 32 * leaf_grow, ly - 4,
                      -side * 55, leaf_grow, droop)

    draw_bud(surface, stem[-1], life)
    draw_flower(surface, stem[-1], life, t, droop)



class FallingPetal:
    __slots__ = ("x", "y", "vx", "vy", "angle", "spin", "phase", "time", "bright")

    def __init__(self, x, y, bright):
        self.x = x
        self.y = y
        self.vx = random.uniform(-30, 30)
        self.vy = random.uniform(-20, 10)
        self.angle = random.uniform(0, 360)
        self.spin = random.uniform(-100, 100)
        self.phase = random.uniform(0, math.tau)
        self.time = 0.0
        self.bright = bright

    def update(self, dt):
        self.time += dt
        self.vy = min(self.vy + 220 * dt, 170)
        self.x += (self.vx + math.sin(self.time * 2.3 + self.phase) * 34) * dt
        self.y += self.vy * dt
        self.angle += self.spin * dt

    def draw(self, surface):
        sprite = petal_sprite(0, 1.0, self.bright)
        sprite = scale_sprite(sprite, ("fall", self.bright), 0.62)
        sprite = pygame.transform.rotate(sprite, self.angle)
        surface.blit(sprite, sprite.get_rect(center=(self.x, self.y)))


def main():
    pygame.init()
    try:
        pygame.mixer.init()
    except pygame.error:
        pass

    screen = pygame.display.set_mode((WIDTH, HEIGHT))
    pygame.display.set_caption("Flor animada - Esc para salir, R para reiniciar")
    clock = pygame.time.Clock()

    prepare()
    background = build_background()

    life = 0.0
    t = 0.0
    falling = []
    running = True

    while running:
        dt = min(clock.tick(FPS) / 1000.0, 0.05)
        t += dt

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            elif event.type == pygame.KEYDOWN:
                if event.key == pygame.K_ESCAPE:
                    running = False
                elif event.key == pygame.K_r:
                    life = 0.0
                    falling.clear()

        life += dt / CYCLE_SECONDS
        if life >= 1.0:
            life = 0.0
            falling.clear()

        droop = smooth(life, WILT_START, 0.22)
        if droop > 0.15 and random.random() < dt * 20 * droop:
            cx, cy = stem_top(t, life)
            angle = random.uniform(0, math.tau)
            radius = random.uniform(70, 150)
            falling.append(FallingPetal(cx + math.cos(angle) * radius,
                                        cy + math.sin(angle) * radius,
                                        random.randrange(len(BRIGHTNESS))))

        for petal in falling:
            petal.update(dt)
        falling = [p for p in falling if p.y < HEIGHT + 120]

        draw_scene(screen, background, life, t)
        for petal in falling:
            petal.draw(screen)

        pygame.display.flip()

    pygame.quit()


if __name__ == "__main__":
    main()
