import time
from time import sleep

import pygame
import random

pygame.init()

# окно
WIDTH = 400
HEIGHT = 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption('Flappy biiiird')

clock = pygame.time.Clock()

# -----------ПТИЦА-------
bird = pygame.Rect(80, 250, 30, 30)
bird_img = pygame.image.load('bird.png')
bird_img = pygame.transform.scale(bird_img, (30, 30))

bird = bird_img.get_rect(topleft=(80, 250))

velocity = 0
gravity = 0.5
jump = -8

# ---------ТРУБЫ-----------

bg_img = pygame.image.load('background.png')
bg_img = pygame.transform.scale(bg_img, (WIDTH, HEIGHT))

bg_x = 0
bg_speed = 1

pipe_x = 400
gap = 150

top_height = random.randint(50, 350)
bottom_y = top_height + gap

pipe_width = 60
speed = 3

game_over = False

# трубы картинками
pipe_img = pygame.image.load('з1.png').convert_alpha()
pipe_img = pygame.transform.scale(pipe_img, (pipe_width, HEIGHT))
pipe_top_img = pygame.transform.flip(pipe_img, False, True)

score = 0
passed = False
font = pygame.font.Font('g.ttf ', 32)

pipe_count = 0

def restart():
    global bird,velocity,pipe_x,top_height,bottom_y,score,passed,game_over,bg_x
    bird.y = 250
    velocity = 0

    pipe_x = WIDTH
    top_height = random.randint(50, 350)
    bottom_y = top_height + gap

    score = 0
    passed = False
    game_over = False

    bg_x = 0

# --------ИГРА---------
running = True
while running:

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_SPACE and not game_over:
                velocity = jump

            if event.key == pygame.K_r and game_over:
                restart()

    if not game_over:
        velocity += gravity
        bird.y += velocity

        bg_x -= bg_speed
        if bg_x <= -WIDTH:
            bg_x = 0

        pipe_x -= speed

        if pipe_x < -pipe_width:
            pipe_x = WIDTH
            top_height = random.randint(50, 350)
            bottom_y = top_height + gap

            passed = False

        top_pipe = pygame.Rect(pipe_x, 0, pipe_width, top_height)
        bottom_pipe = pygame.Rect(pipe_x, bottom_y, pipe_width, HEIGHT - bottom_y)

        if bird.colliderect(top_pipe) or bird.colliderect(bottom_pipe):
            game_over = True
        if bird.bottom > HEIGHT:
            game_over = True

        if not passed and pipe_x + pipe_width < bird.x:
            score += 1
            passed = True
            pipe_count += 1

            # Каждые 3 трубы скорость увеличивается на 1
            if pipe_count % 2 == 0:
                pipe_count = 0
                speed += 1

            game_over = False



                # -------- ОТРИСОВКА --------
    screen.blit(bg_img, (bg_x, 0))
    screen.blit(bg_img, (bg_x + WIDTH, 0))


    if game_over == False:
        screen.fill((135, 206, 235))

        screen.blit(bird_img, bird)

        # нижняя труба
        screen.blit(pipe_img, (pipe_x, bottom_y))

        # верхняя труба (ВАЖНО: top_height - HEIGHT)
        screen.blit(pipe_top_img, (pipe_x, top_height - HEIGHT))



    score_text = font.render(f'Score: {score}', True, (0, 255, 255))

    screen.blit(score_text, (10, 10))

    if game_over:
        over_text = font.render("game over", True, (255,255,255))
        hint_text = font.render("Press r to restart", True, (255,255,255))

        screen.blit(over_text,over_text .get_rect (center =(WIDTH//2, HEIGHT//2 -20)))
        screen.blit(hint_text,hint_text .get_rect (center = (WIDTH//2, HEIGHT//2 +30)))

    pygame.display.flip()
    clock.tick(60)

pygame.quit()
