### 무지개 벽돌깨기
```c
#include "raylib.h"
#include <math.h>

#define SCREEN_WIDTH 1000
#define SCREEN_HEIGHT 700

#define BRICK_ROWS 7
#define BRICK_COLS 12

#define PADDLE_WIDTH 120
#define PADDLE_HEIGHT 20

#define BALL_RADIUS 10

typedef struct
{
    Rectangle rect;
    Color color;
    bool active;
} Brick;

static Color RainbowColor(int row)
{
    Color colors[7] = {
        RED,
        ORANGE,
        YELLOW,
        GREEN,
        SKYBLUE,
        BLUE,
        VIOLET };

    return colors[row % 7];
}

int main(void)
{
    InitWindow(SCREEN_WIDTH, SCREEN_HEIGHT, "Rainbow Breakout");

    SetTargetFPS(60);

    Rectangle paddle = {
        SCREEN_WIDTH / 2 - PADDLE_WIDTH / 2,
        SCREEN_HEIGHT - 50,
        PADDLE_WIDTH,
        PADDLE_HEIGHT };

    Vector2 ballPos = {
        SCREEN_WIDTH / 2.0f,
        SCREEN_HEIGHT / 2.0f };

    Vector2 ballSpeed = {
        6.0f,
        -6.0f };

    Brick bricks[BRICK_ROWS][BRICK_COLS];

    float brickWidth = 75;
    float brickHeight = 25;
    float startX = 40;
    float startY = 60;

    int score = 0;
    int remaining = BRICK_ROWS * BRICK_COLS;

    bool gameOver = false;
    bool victory = false;

    for (int row = 0; row < BRICK_ROWS; row++)
    {
        for (int col = 0; col < BRICK_COLS; col++)
        {
            bricks[row][col].rect = (Rectangle){
                startX + col * (brickWidth + 4),
                startY + row * (brickHeight + 4),
                brickWidth,
                brickHeight };

            bricks[row][col].color = RainbowColor(row);
            bricks[row][col].active = true;
        }
    }

    while (!WindowShouldClose())
    {
        if (!gameOver && !victory)
        {
            // Paddle movement
            if (IsKeyDown(KEY_LEFT))
                paddle.x -= 8;

            if (IsKeyDown(KEY_RIGHT))
                paddle.x += 8;

            if (paddle.x < 0)
                paddle.x = 0;

            if (paddle.x + paddle.width > SCREEN_WIDTH)
                paddle.x = SCREEN_WIDTH - paddle.width;

            // Ball movement
            ballPos.x += ballSpeed.x;
            ballPos.y += ballSpeed.y;

            // Wall collision
            if (ballPos.x <= BALL_RADIUS ||
                ballPos.x >= SCREEN_WIDTH - BALL_RADIUS)
            {
                ballSpeed.x *= -1;
            }

            if (ballPos.y <= BALL_RADIUS)
            {
                ballSpeed.y *= -1;
            }

            // Lose
            if (ballPos.y > SCREEN_HEIGHT)
            {
                gameOver = true;
            }

            // Paddle collision
            Rectangle ballRect = {
                ballPos.x - BALL_RADIUS,
                ballPos.y - BALL_RADIUS,
                BALL_RADIUS * 2,
                BALL_RADIUS * 2 };

            if (CheckCollisionRecs(ballRect, paddle))
            {
                float hitPos =
                    (ballPos.x - paddle.x) / paddle.width;

                float angle =
                    (hitPos - 0.5f) * 2.0f;

                ballSpeed.x = angle * 8.0f;
                ballSpeed.y = -fabsf(ballSpeed.y);
            }

            // Brick collision
            for (int row = 0; row < BRICK_ROWS; row++)
            {
                for (int col = 0; col < BRICK_COLS; col++)
                {
                    if (!bricks[row][col].active)
                        continue;

                    if (CheckCollisionRecs(
                        ballRect,
                        bricks[row][col].rect))
                    {
                        bricks[row][col].active = false;
                        ballSpeed.y *= -1;

                        score += 100;
                        remaining--;

                        if (remaining == 0)
                        {
                            victory = true;
                        }

                        goto collisionEnd;
                    }
                }
            }

        collisionEnd:;
        }

        BeginDrawing();

        ClearBackground(BLACK);

        // Bricks
        for (int row = 0; row < BRICK_ROWS; row++)
        {
            for (int col = 0; col < BRICK_COLS; col++)
            {
                if (bricks[row][col].active)
                {
                    DrawRectangleRounded(
                        bricks[row][col].rect,
                        0.2f,
                        8,
                        bricks[row][col].color);
                }
            }
        }

        // Paddle
        DrawRectangleRounded(
            paddle,
            0.4f,
            8,
            WHITE);

        // Ball
        DrawCircleV(ballPos,
            BALL_RADIUS,
            GOLD);

        DrawText(
            TextFormat("Score : %d", score),
            20,
            15,
            30,
            WHITE);

        if (gameOver)
        {
            DrawText(
                "GAME OVER",
                SCREEN_WIDTH / 2 - 180,
                SCREEN_HEIGHT / 2 - 30,
                60,
                RED);

            DrawText(
                "Press R to Restart",
                SCREEN_WIDTH / 2 - 130,
                SCREEN_HEIGHT / 2 + 40,
                30,
                WHITE);

            if (IsKeyPressed(KEY_R))
            {
                ballPos = (Vector2){
                    SCREEN_WIDTH / 2.0f,
                    SCREEN_HEIGHT / 2.0f };

                ballSpeed = (Vector2){
                    6.0f,
                    -6.0f };

                score = 0;
                remaining = BRICK_ROWS * BRICK_COLS;
                gameOver = false;

                for (int row = 0; row < BRICK_ROWS; row++)
                {
                    for (int col = 0; col < BRICK_COLS; col++)
                    {
                        bricks[row][col].active = true;
                    }
                }
            }
        }

        if (victory)
        {
            DrawText(
                "YOU WIN!",
                SCREEN_WIDTH / 2 - 150,
                SCREEN_HEIGHT / 2 - 30,
                60,
                GREEN);

            DrawText(
                "Press R to Play Again",
                SCREEN_WIDTH / 2 - 150,
                SCREEN_HEIGHT / 2 + 40,
                30,
                WHITE);

            if (IsKeyPressed(KEY_R))
            {
                ballPos = (Vector2){
                    SCREEN_WIDTH / 2.0f,
                    SCREEN_HEIGHT / 2.0f };

                ballSpeed = (Vector2){
                    6.0f,
                    -6.0f };

                score = 0;
                remaining = BRICK_ROWS * BRICK_COLS;
                victory = false;

                for (int row = 0; row < BRICK_ROWS; row++)
                {
                    for (int col = 0; col < BRICK_COLS; col++)
                    {
                        bricks[row][col].active = true;
                    }
                }
            }
        }

        EndDrawing();
    }

    CloseWindow();
    return 0;
}
```
