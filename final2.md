### 테트리스
```c

#include "raylib.h"
#include <stdlib.h>
#include <time.h>
#include <stdbool.h>

#define BOARD_WIDTH 10
#define BOARD_HEIGHT 20
#define CELL_SIZE 30

#define SCREEN_WIDTH 600
#define SCREEN_HEIGHT 700

#define BOARD_X 40
#define BOARD_Y 50

#define EMPTY 0

// 테트로미노
const int SHAPES[7][4][4] =
{
    {
        {0,0,0,0},
        {1,1,1,1},
        {0,0,0,0},
        {0,0,0,0}
    },
    {
        {0,1,1,0},
        {0,1,1,0},
        {0,0,0,0},
        {0,0,0,0}
    },
    {
        {0,1,0,0},
        {1,1,1,0},
        {0,0,0,0},
        {0,0,0,0}
    },
    {
        {0,1,1,0},
        {1,1,0,0},
        {0,0,0,0},
        {0,0,0,0}
    },
    {
        {1,1,0,0},
        {0,1,1,0},
        {0,0,0,0},
        {0,0,0,0}
    },
    {
        {1,0,0,0},
        {1,1,1,0},
        {0,0,0,0},
        {0,0,0,0}
    },
    {
        {0,0,1,0},
        {1,1,1,0},
        {0,0,0,0},
        {0,0,0,0}
    }
};

const Color COLORS[7] =
{
    { 102, 191, 255, 255 },  // I - Sky Blue
    { 253, 249,   0, 255 },  // O - Yellow
    { 200, 122, 255, 255 },  // T - Purple
    {   0, 228,  48, 255 },  // S - Green
    { 230,  41,  55, 255 },  // Z - Red
    {   0, 121, 241, 255 },  // J - Blue
    { 255, 161,   0, 255 }   // L - Orange
};

typedef struct
{
    int x;
    int y;
    int type;
} Piece;

// 전역 변수
int board[BOARD_HEIGHT][BOARD_WIDTH];
int activeShape[4][4];

Piece currentPiece;
Piece nextPiece;

int score = 0;
int lines = 0;
int level = 1;

float dropTimer = 0.0f;
float dropInterval = 0.7f;

bool gameOver = false;

// 함수 선언
void ResetGame(void);
void SpawnPiece(Piece* piece, int type);
void LoadShape(int type);
bool IsCollision(int x, int y);
void MovePiece(int dx, int dy);
void RotatePiece(void);
void LockPiece(void);
void ClearLines(void);
void UpdateGame(void);
void DrawGame(void);
void DrawBlock(int x, int y, Color color);
void DrawNextPiece(void);
void DrawUI(void);

// 블록 생성
void SpawnPiece(Piece* piece, int type)
{
    piece->x = 3;
    piece->y = 0;
    piece->type = type;
}

// 블록 모양 불러오기
void LoadShape(int type)
{
    int x, y;

    for (y = 0; y < 4; y++)
    {
        for (x = 0; x < 4; x++)
        {
            activeShape[y][x] = SHAPES[type][y][x];
        }
    }
}

// 충돌 검사
bool IsCollision(int newX, int newY)
{
    int x, y;

    for (y = 0; y < 4; y++)
    {
        for (x = 0; x < 4; x++)
        {
            if (activeShape[y][x] == 0)
                continue;

            int bx = newX + x;
            int by = newY + y;

            if (bx < 0 || bx >= BOARD_WIDTH)
                return true;

            if (by >= BOARD_HEIGHT)
                return true;

            if (by >= 0 && board[by][bx] != EMPTY)
                return true;
        }
    }

    return false;
}

// 블록 이동
void MovePiece(int dx, int dy)
{
    if (!IsCollision(currentPiece.x + dx,
        currentPiece.y + dy))
    {
        currentPiece.x += dx;
        currentPiece.y += dy;
    }
}

// 블록 회전
void RotatePiece(void)
{
    int rotated[4][4] = { 0 };
    int old[4][4];

    int x, y;

    for (y = 0; y < 4; y++)
    {
        for (x = 0; x < 4; x++)
        {
            rotated[y][x] = activeShape[3 - x][y];
            old[y][x] = activeShape[y][x];
        }
    }

    for (y = 0; y < 4; y++)
    {
        for (x = 0; x < 4; x++)
        {
            activeShape[y][x] = rotated[y][x];
        }
    }

    if (IsCollision(currentPiece.x, currentPiece.y))
    {
        for (y = 0; y < 4; y++)
        {
            for (x = 0; x < 4; x++)
            {
                activeShape[y][x] = old[y][x];
            }
        }
    }
}

// 블록 고정
void LockPiece(void)
{
    int x, y;

    for (y = 0; y < 4; y++)
    {
        for (x = 0; x < 4; x++)
        {
            if (activeShape[y][x])
            {
                int bx = currentPiece.x + x;
                int by = currentPiece.y + y;

                if (bx >= 0 && bx < BOARD_WIDTH &&
                    by >= 0 && by < BOARD_HEIGHT)
                {
                    board[by][bx] = currentPiece.type + 1;
                }
            }
        }
    }
}

// 줄 제거
void ClearLines(void)
{
    int y, x, row;
    int cleared = 0;

    for (y = BOARD_HEIGHT - 1; y >= 0; y--)
    {
        bool full = true;

        for (x = 0; x < BOARD_WIDTH; x++)
        {
            if (board[y][x] == EMPTY)
            {
                full = false;
                break;
            }
        }

        if (full)
        {
            cleared++;

            for (row = y; row > 0; row--)
            {
                for (x = 0; x < BOARD_WIDTH; x++)
                {
                    board[row][x] = board[row - 1][x];
                }
            }

            for (x = 0; x < BOARD_WIDTH; x++)
            {
                board[0][x] = EMPTY;
            }

            y++;
        }
    }

    const int points[5] = { 0, 100, 300, 500, 800 };

    if (cleared > 0)
    {
        score += points[cleared] * level;
        lines += cleared;

        level = lines / 10 + 1;

        dropInterval = 0.7f - (float)(level - 1) * 0.06f;

        if (dropInterval < 0.08f)
            dropInterval = 0.08f;
    }
}

// 블록 그리기
void DrawBlock(int x, int y, Color color)
{
    float px = (float)(BOARD_X + x * CELL_SIZE);
    float py = (float)(BOARD_Y + y * CELL_SIZE);

    Rectangle rect =
    {
        px,
        py,
        (float)(CELL_SIZE - 1),
        (float)(CELL_SIZE - 1)
    };

    DrawRectangleRec(rect, color);
    DrawRectangleLinesEx(rect, 1.0f, DARKGRAY);
}

// 게임 보드 그리기
void DrawGame(void)
{
    int x, y;

    DrawRectangle(
        BOARD_X,
        BOARD_Y,
        BOARD_WIDTH * CELL_SIZE,
        BOARD_HEIGHT * CELL_SIZE,
        (Color) {
        20, 20, 30, 255
    }
    );

    // 고정 블록
    for (y = 0; y < BOARD_HEIGHT; y++)
    {
        for (x = 0; x < BOARD_WIDTH; x++)
        {
            if (board[y][x] != EMPTY)
            {
                DrawBlock(
                    x,
                    y,
                    COLORS[board[y][x] - 1]
                );
            }
        }
    }

    // 현재 블록
    for (y = 0; y < 4; y++)
    {
        for (x = 0; x < 4; x++)
        {
            if (activeShape[y][x])
            {
                DrawBlock(
                    currentPiece.x + x,
                    currentPiece.y + y,
                    COLORS[currentPiece.type]
                );
            }
        }
    }

    // 격자
    for (x = 0; x <= BOARD_WIDTH; x++)
    {
        DrawLine(
            BOARD_X + x * CELL_SIZE,
            BOARD_Y,
            BOARD_X + x * CELL_SIZE,
            BOARD_Y + BOARD_HEIGHT * CELL_SIZE,
            DARKGRAY
        );
    }

    for (y = 0; y <= BOARD_HEIGHT; y++)
    {
        DrawLine(
            BOARD_X,
            BOARD_Y + y * CELL_SIZE,
            BOARD_X + BOARD_WIDTH * CELL_SIZE,
            BOARD_Y + y * CELL_SIZE,
            DARKGRAY
        );
    }
}

// 다음 블록 그리기
void DrawNextPiece(void)
{
    int x, y;

    DrawText("NEXT", 390, 80, 24, WHITE);

    for (y = 0; y < 4; y++)
    {
        for (x = 0; x < 4; x++)
        {
            if (SHAPES[nextPiece.type][y][x])
            {
                DrawRectangle(
                    390 + x * 22,
                    120 + y * 22,
                    21,
                    21,
                    COLORS[nextPiece.type]
                );
            }
        }
    }
}

// UI
void DrawUI(void)
{
    DrawText("TETRIS", 390, 30, 30, GOLD);

    DrawText("SCORE", 390, 240, 20, GRAY);
    DrawText(TextFormat("%d", score), 390, 270, 30, WHITE);

    DrawText("LINES", 390, 330, 20, GRAY);
    DrawText(TextFormat("%d", lines), 390, 360, 30, WHITE);

    DrawText("LEVEL", 390, 420, 20, GRAY);
    DrawText(TextFormat("%d", level), 390, 450, 30, WHITE);

    DrawText("CONTROLS", 390, 520, 18, GOLD);
    DrawText("LEFT / RIGHT : Move", 390, 550, 13, WHITE);
    DrawText("UP : Rotate", 390, 570, 13, WHITE);
    DrawText("DOWN : Soft Drop", 390, 590, 13, WHITE);
    DrawText("SPACE : Hard Drop", 390, 610, 13, WHITE);
}

// 새 블록
void ResetGame(void)
{
    int x, y;

    for (y = 0; y < BOARD_HEIGHT; y++)
    {
        for (x = 0; x < BOARD_WIDTH; x++)
        {
            board[y][x] = EMPTY;
        }
    }

    score = 0;
    lines = 0;
    level = 1;

    dropTimer = 0.0f;
    dropInterval = 0.7f;
    gameOver = false;

    SpawnPiece(&currentPiece, GetRandomValue(0, 6));
    SpawnPiece(&nextPiece, GetRandomValue(0, 6));

    LoadShape(currentPiece.type);

    if (IsCollision(currentPiece.x, currentPiece.y))
        gameOver = true;
}

// 다음 블록으로 교체
void NextPiece(void)
{
    currentPiece = nextPiece;

    SpawnPiece(&nextPiece, GetRandomValue(0, 6));

    LoadShape(currentPiece.type);

    if (IsCollision(currentPiece.x, currentPiece.y))
        gameOver = true;
}

// 게임 업데이트
void UpdateGame(void)
{
    float dt;

    if (gameOver)
    {
        if (IsKeyPressed(KEY_ENTER))
            ResetGame();

        return;
    }

    if (IsKeyPressed(KEY_LEFT))
        MovePiece(-1, 0);

    if (IsKeyPressed(KEY_RIGHT))
        MovePiece(1, 0);

    if (IsKeyPressed(KEY_UP))
        RotatePiece();

    if (IsKeyPressed(KEY_SPACE))
    {
        while (!IsCollision(
            currentPiece.x,
            currentPiece.y + 1))
        {
            currentPiece.y++;
        }

        LockPiece();
        ClearLines();
        NextPiece();

        return;
    }

    dt = GetFrameTime();

    if (IsKeyDown(KEY_DOWN))
        dt *= 10.0f;

    dropTimer += dt;

    if (dropTimer >= dropInterval)
    {
        dropTimer = 0.0f;

        if (!IsCollision(
            currentPiece.x,
            currentPiece.y + 1))
        {
            currentPiece.y++;
        }
        else
        {
            LockPiece();
            ClearLines();
            NextPiece();
        }
    }
}

// 메인 함수
int main(void)
{
    InitWindow(
        SCREEN_WIDTH,
        SCREEN_HEIGHT,
        "Tetris - raylib"
    );

    SetTargetFPS(60);
    SetRandomSeed((unsigned int)time(NULL));

    ResetGame();

    while (!WindowShouldClose())
    {
        UpdateGame();

        BeginDrawing();

        ClearBackground((Color) { 15, 15, 25, 255 });

        DrawGame();
        DrawNextPiece();
        DrawUI();

        if (gameOver)
        {
            DrawRectangle(
                0, 0,
                SCREEN_WIDTH,
                SCREEN_HEIGHT,
                (Color) {
                0, 0, 0, 170
            }
            );

            DrawText(
                "GAME OVER",
                150, 280, 40, RED
            );

            DrawText(
                "Press ENTER to Restart",
                130, 340, 22, WHITE
            );
        }

        EndDrawing();
    }

    CloseWindow();

    return 0;
}

```
