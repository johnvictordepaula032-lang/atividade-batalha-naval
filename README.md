#include <stdio.h>
#include <stdlib.h> // Para a função exit() em caso de erro

// --- Constantes do Jogo ---
#define TAMANHO_TABULEIRO 10
#define TAMANHO_NAVIO 3
#define AGUA 0
#define NAVIO 3

// --- Protótipos de Funções ---
void inicializarTabuleiro(int tabuleiro[TAMANHO_TABULEIRO][TAMANHO_TABULEIRO]);
int posicionarNavio(int tabuleiro[TAMANHO_TABULEIRO][TAMANHO_TABULEIRO], int linhaInicial, int colunaInicial, char orientacao);
void exibirTabuleiro(int tabuleiro[TAMANHO_TABULEIRO][TAMANHO_TABULEIRO]);

// --- Função Principal ---
int main() {
    // Declaração da matriz que representa o tabuleiro 10x10
    int tabuleiro[TAMANHO_TABULEIRO][TAMANHO_TABULEIRO];

    // Vetores conceituais para representar os navios (tamanho 3)
    int navioHorizontal[TAMANHO_NAVIO];
    int navioVertical[TAMANHO_NAVIO];
    
    // Inicializa os vetores com o valor NAVIO (3)
    for (int i = 0; i < TAMANHO_NAVIO; i++) {
        navioHorizontal[i] = NAVIO;
        navioVertical[i] = NAVIO;
    }

    // 1. Inicializa o tabuleiro com água (0)
    inicializarTabuleiro(tabuleiro);
    
    // --- Coordenadas Iniciais dos Navios (Definidas no Código) ---
    // Navio Horizontal: Começa na linha 2, coluna 1
    int h_linha = 2;
    int h_coluna = 1;
    char h_orientacao = 'H'; // Horizontal

    // Navio Vertical: Começa na linha 5, coluna 5
    int v_linha = 5;
    int v_coluna = 5;
    char v_orientacao = 'V'; // Vertical

    // --- Posicionamento e Validação dos Navios ---
    printf("🚢 Tentando posicionar Navio Horizontal (Tamanho %d) em (%d, %d)...\n", 
           TAMANHO_NAVIO, h_linha, h_coluna);
    if (!posicionarNavio(tabuleiro, h_linha, h_coluna, h_orientacao)) {
        printf("ERRO: O Navio Horizontal nao pode ser posicionado. Encerrando.\n");
        return 1;
    }
    printf("✅ Navio Horizontal posicionado com sucesso.\n");

    printf("\n🚢 Tentando posicionar Navio Vertical (Tamanho %d) em (%d, %d)...\n", 
           TAMANHO_NAVIO, v_linha, v_coluna);
    if (!posicionarNavio(tabuleiro, v_linha, v_coluna, v_orientacao)) {
        printf("ERRO: O Navio Vertical nao pode ser posicionado. Encerrando.\n");
        return 1;
    }
    printf("✅ Navio Vertical posicionado com sucesso.\n");

    // --- Exibição do Tabuleiro Final ---
    printf("\n--- Tabuleiro de Batalha Naval (%dx%d) ---\n", TAMANHO_TABULEIRO, TAMANHO_TABULEIRO);
    exibirTabuleiro(tabuleiro);
    printf("Legenda: 0 = Agua, 3 = Navio\n");

    return 0; // Saída bem-sucedida
}

// ---------------------------------------------------------------------

/**
 * @brief Inicializa todas as posições do tabuleiro com o valor AGUA (0).
 * @param tabuleiro A matriz 10x10 que representa o tabuleiro.
 */
void inicializarTabuleiro(int tabuleiro[TAMANHO_TABULEIRO][TAMANHO_TABULEIRO]) {
    printf("🛠️ Inicializando tabuleiro %dx%d com agua (0)...\n", TAMANHO_TABULEIRO, TAMANHO_TABULEIRO);
    // Loops aninhados para percorrer cada linha (i) e coluna (j)
    for (int i = 0; i < TAMANHO_TABULEIRO; i++) {
        for (int j = 0; j < TAMANHO_TABULEIRO; j++) {
            tabuleiro[i][j] = AGUA;
        }
    }
}

/**
 * @brief Tenta posicionar um navio no tabuleiro, validando limites e sobreposição.
 * @param tabuleiro A matriz 10x10 do jogo.
 * @param linhaInicial Linha de início do navio (0 a 9).
 * @param colunaInicial Coluna de início do navio (0 a 9).
 * @param orientacao 'H' para horizontal, 'V' para vertical.
 * @return 1 se o navio foi posicionado com sucesso, 0 se houve erro.
 */
int posicionarNavio(int tabuleiro[TAMANHO_TABULEIRO][TAMANHO_TABULEIRO], 
                   int linhaInicial, int colunaInicial, char orientacao) {
    
    // --- 1. Validação de Limites ---
    
    if (linhaInicial < 0 || linhaInicial >= TAMANHO_TABULEIRO ||
        colunaInicial < 0 || colunaInicial >= TAMANHO_TABULEIRO) {
        printf("❌ Erro de limite: Coordenadas iniciais (%d, %d) fora do tabuleiro.\n", linhaInicial, colunaInicial);
        return 0;
    }

    if (orientacao == 'H' && colunaInicial + TAMANHO_NAVIO > TAMANHO_TABULEIRO) {
        printf("❌ Erro de limite: Navio Horizontal extrapola a coluna %d.\n", TAMANHO_TABULEIRO - 1);
        return 0;
    } else if (orientacao == 'V' && linhaInicial + TAMANHO_NAVIO > TAMANHO_TABULEIRO) {
        printf("❌ Erro de limite: Navio Vertical extrapola a linha %d.\n", TAMANHO_TABULEIRO - 1);
        return 0;
    } else if (orientacao != 'H' && orientacao != 'V') {
        printf("❌ Erro: Orientacao invalida ('%c').\n", orientacao);
        return 0;
    }

    // --- 2. Validação de Sobreposição ---
    
    for (int i = 0; i < TAMANHO_NAVIO; i++) {
        int linha = (orientacao == 'V') ? linhaInicial + i : linhaInicial;
        int coluna = (orientacao == 'H') ? colunaInicial + i : colunaInicial;
        
        if (tabuleiro[linha][coluna] == NAVIO) {
            printf("❌ Erro de sobreposicao em (%d, %d).\n", linha, coluna);
            return 0;
        }
    }

    // --- 3. Posicionamento ---
    
    for (int i = 0; i < TAMANHO_NAVIO; i++) {
        if (orientacao == 'H') {
            tabuleiro[linhaInicial][colunaInicial + i] = NAVIO;
        } else if (orientacao == 'V') {
            tabuleiro[linhaInicial + i][colunaInicial] = NAVIO;
        }
    }

    return 1;
}

/**
 * @brief Exibe o tabuleiro no console de forma organizada.
 * @param tabuleiro A matriz 10x10 do jogo.
 */
void exibirTabuleiro(int tabuleiro[TAMANHO_TABULEIRO][TAMANHO_TABULEIRO]) {
    
    // Imprime o cabeçalho das colunas
    printf("   "); 
    for (int j = 0; j < TAMANHO_TABULEIRO; j++) {
        printf(" %d", j);
    }
    printf("\n");
    
    // Linha separadora
    printf("  +");
    for (int j = 0; j < TAMANHO_TABULEIRO; j++) {
        printf("--");
    }
    printf("\n");

    // Exibe o conteúdo da matriz
    for (int i = 0; i < TAMANHO_TABULEIRO; i++) {
        printf("%d |", i); // Índice da linha
        
        for (int j = 0; j < TAMANHO_TABULEIRO; j++) {
            printf(" %d", tabuleiro[i][j]);
        }
        printf("\n");
    }
}
