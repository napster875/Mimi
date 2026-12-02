import math
import os
import random
import pygame

WIDTH, HEIGHT = 2000, 1200
BACKGROUND_COLOR = (0, 0, 0)
FPS = 60
SCALE = 20


WORDS = ["love you", "Love You", "LOVE YOU"]
CENTER_TEXT = " Love You "
COLORS = [
    (70, 130, 180),
    (30, 144, 255),  
    (0, 191, 255),  
    (100, 149, 237), 
    (65, 105, 225)
    ]


class Particle:
    __slots__ = ('x', 'y', 'order', 'kind', 'word', 'color', 'alpha', 'flicker',
                 'font', 'delay', 'size_mult', 'glyph', 'glow_big', 'glow_small')
    
    def __init__(self, x, y, order, kind):
        self.x = x
        self.y = y
        self.order = order
        self.kind = kind
        self.word = random.choice(WORDS)
        self.color = random.choice(COLORS)
        self.alpha = 0
        self.flicker = random.uniform(0, math.pi * 2)
        self.font = None
        self.delay = 0
        self.size_mult = random.uniform(0.85, 1.15)
        self.glyph = None
        self.glow_big = None
        self.glow_small = None

def heart_xy(t):
    x = 16 * (math.sin(t) ** 3)
    y = 13 * math.cos(t) - 5 * math.cos(2 * t) - 2 * math.cos(3 * t) - math.cos(4 * t)
    return x, -y

def to_screen(x, y):
    return x * SCALE + WIDTH / 2, y * SCALE + HEIGHT / 2 

def build_outline_particles(n_outline, min_gap=30):
    particles = []
    placed = []
    for i in range(n_outline):
        t = (i / n_outline) * 2 * math.pi
        bx, by = heart_xy(t)
        sx, sy = to_screen(bx, by)
        if any(math.hypot(sx - px, sy - py) < min_gap for (px, py) in placed):
            continue
        placed.append((sx, sy))
        particles.append(Particle(sx, sy, i, "outline"))
    return particles

def build_fill_particles(n_fill, min_gap=46):
    particles = []
    placed = []
    attempts = 0
    max_attempts = n_fill * 80
    
    while len(particles) < n_fill and attempts < max_attempts:
        attempts += 1
        t = random.uniform(0, 2 * math.pi)
        r = random.uniform(0.0, 0.86)
        bx, by = heart_xy(t)
        px, py = bx * r, by * r
        sx, sy = to_screen(px, py)
        
        if any(math.hypot(sx - qx, sy - qy) < min_gap for (qx, qy) in placed):
            continue
            
        placed.append((sx, sy))
        particles.append(Particle(sx, sy, random.randint(0, 320), "fill"))
    
    return particles

def precompute_particle_text(particle):
    """Renderiza la palabra una sola vez (y sus halos) para no repetirlo en cada frame."""
    size = max(8, int(particle.font.get_height() * particle.size_mult))
    glyph_font = pygame.font.Font(None, size)
    base = glyph_font.render(particle.word, True, particle.color)

    particle.glyph = base
    particle.glow_big = pygame.transform.smoothscale(
        base,
        (max(1, int(base.get_width() * 2.4)), max(1, int(base.get_height() * 2.4)))
    )
    particle.glow_small = pygame.transform.smoothscale(
        base,
        (max(1, int(base.get_width() * 1.6)), max(1, int(base.get_height() * 1.6)))
    )

def draw_glow_text(glow_layer, screen_layer, particle, alpha):
    if alpha <= 0 or particle.glyph is None:
        return

    x, y = particle.x, particle.y
    txt = particle.glyph
    txt.set_alpha(alpha)
    txt_rect = txt.get_rect(center=(x, y))

    if alpha > 10:
        glow_big = particle.glow_big
        glow_big.set_alpha(max(0, alpha // 7))
        glow_layer.blit(glow_big, glow_big.get_rect(center=(x, y)))

        glow_small = particle.glow_small
        glow_small.set_alpha(max(0, alpha // 3))
        glow_layer.blit(glow_small, glow_small.get_rect(center=(x, y)))

    screen_layer.blit(txt, txt_rect)

def main():
    pygame.init()

    # La musica es opcional: si no existe el mp3 o no hay audio, el dibujo sigue.
    try:
        pygame.mixer.init()
        audio_path = os.path.join(os.path.dirname(os.path.abspath(__file__)), "love_you.mp3")
        if os.path.exists(audio_path):
            pygame.mixer.music.load(audio_path)
            pygame.mixer.music.play()
        else:
            print("Aviso: no se encontro love_you.mp3, se continua sin musica.")
    except Exception as e:
        print("Aviso: no se pudo reproducir la musica:", e)

    screen = pygame.display.set_mode((WIDTH, HEIGHT), pygame.DOUBLEBUF)
    pygame.display.set_caption("I love you <3")
    clock = pygame.time.Clock()
    
    font_outline = pygame.font.SysFont("arial", 20, bold=True)
    font_fill = pygame.font.SysFont("arial", 17, bold=True)
    font_center = pygame.font.SysFont("georgia", 54, bold=True)
    
    background = pygame.Surface((WIDTH, HEIGHT))
    background.fill(BACKGROUND_COLOR)
    
    outline = build_outline_particles(n_outline=160)
    fill = build_fill_particles(n_fill=130)
    
    outline_span = max(p.order for p in outline) if outline else 0
    frames_per_step = 1.6
    fill_start_frame = int(outline_span * frames_per_step) + 30
    
    for p in fill:
        p.delay = fill_start_frame + p.order
    for p in outline:
        p.delay = int(p.order * frames_per_step)
    
    particles = outline + fill
    for p in particles:
        p.font = font_outline if p.kind == "outline" else font_fill
        precompute_particle_text(p)
    
    running = True
    frame = 0
    glow_layer = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
    text_layer = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
    
    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT or (event.type == pygame.KEYDOWN and event.key == pygame.K_ESCAPE):
                running = False
        
        screen.blit(background, (0, 0))
        glow_layer.fill((0, 0, 0, 0))
        text_layer.fill((0, 0, 0, 0))
        frame += 1
        
        for p in particles:
            if frame > p.delay and p.alpha < 255:
                p.alpha = min(255, p.alpha + 14 + random.randint(0, 4))
            
            if p.alpha >= 255:
                flick = 0.75 + 0.25 * math.sin(frame * 0.04 + p.flicker)
            else:
                flick = 1.0
            
            alpha = int(p.alpha * flick)
            if alpha <= 0:
                continue
            
            draw_glow_text(glow_layer, text_layer, p, alpha)
        
        screen.blit(glow_layer, (0, 0))
        screen.blit(text_layer, (0, 0))
        
        center_start = fill_start_frame + 200
        if frame > center_start:
            progress = min(1.0, (frame - center_start) / 60)
            center_alpha = int(255 * (1 - math.exp(-progress * 8)))
            
            pulse = 1.0 + 0.025 * math.sin(frame * 0.05)
            center_surf = font_center.render(CENTER_TEXT, True, (255, 250, 245))
            
            new_width = int(center_surf.get_width() * pulse)
            new_height = int(center_surf.get_height() * pulse)
            if new_width > 0 and new_height > 0:
                center_surf = pygame.transform.smoothscale(center_surf, (new_width, new_height))
            
            center_surf.set_alpha(center_alpha)
            
            if center_alpha > 10:
                glow_center = pygame.transform.smoothscale(
                    center_surf, (int(center_surf.get_width() * 1.4), int(center_surf.get_height() * 1.4))
                )
                glow_center.set_alpha(center_alpha // 5)
                glow_rect = glow_center.get_rect(center=(WIDTH/2, HEIGHT/2))
                screen.blit(glow_center, glow_rect)
            
            text_rect = center_surf.get_rect(center=(WIDTH/2, HEIGHT/2))
            screen.blit(center_surf, text_rect)
        
        pygame.display.flip()
        clock.tick(FPS)
    
    pygame.quit()

if __name__ == "__main__":
    try:
        main()
    except Exception as e:
        print("OCURRIO UN ERROR:", e)
        import traceback
        traceback.print_exc()
