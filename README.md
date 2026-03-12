#include <iostream>
#include <vector>
#include <string>

using namespace std;

// --- Estruturas de Dados ---

struct Conteudo {
    string titulo;
    string descricao;
};

struct Tarefa {
    int dia;
    Conteudo conteudo;
    bool concluido;
};

struct Usuario {
    string nome;
    int horasPorDia;
    int diasSemana;
};

// --- Variáveis Globais ---

Usuario usuario;
vector<Conteudo> trilha;
vector<Tarefa> cronograma;

// --- Implementação das Funções ---

void carregarConteudos() {
    trilha.push_back({"Introducao a Logica", "Aprender o conceito de algoritmo"});
    trilha.push_back({"Sequencia Logica", "Criar passos sequenciais no Scratch"});
    trilha.push_back({"Variaveis", "Introducao ao armazenamento de dados"});
    trilha.push_back({"Condicionais", "Aprender IF e decisões"});
    trilha.push_back({"Loops", "Repeticao de comandos"});
    trilha.push_back({"Eventos", "Interacoes no Scratch"});
    trilha.push_back({"Criacao de Jogo Simples", "Projeto pratico"});
}


void cadastrarUsuario() {
    cout << "Digite seu nome: ";
    getline(cin, usuario.nome);

    cout << "Horas disponiveis por dia: ";
    cin >> usuario.horasPorDia;

    cout << "Quantos dias por semana voce pretende estudar: ";
    cin >> usuario.diasSemana;

    cin.ignore();
}


void gerarCronograma() {
    cronograma.clear();
    int dia = 1;

    for (size_t i = 0; i < trilha.size(); i++) {
        Tarefa nova;
        nova.dia = dia;
        nova.conteudo = trilha[i];
        nova.concluido = false;

        cronograma.push_back(nova);

        dia++;
        if (dia > usuario.diasSemana)
            dia = 1;
    }

    cout << "\nCronograma gerado com sucesso!\n";
}


void mostrarCronograma() {
    cout << "\n===== CRONOGRAMA DE ESTUDOS =====\n";

    for (size_t i = 0; i < cronograma.size(); i++) {
        cout << i + 1 << ". Dia " << cronograma[i].dia << " - "
             << cronograma[i].conteudo.titulo << endl;

        cout << "   Atividade: " << cronograma[i].conteudo.descricao << endl;
        cout << "   Status: ";

        if (cronograma[i].concluido)
            cout << "Concluido\n";
        else
            cout << "Pendente\n";
    }
}


void concluirTarefa() {
    int escolha;
    mostrarCronograma();

    cout << "\nDigite o numero da tarefa concluida: ";
    cin >> escolha;

    if (escolha > 0 && escolha <= cronograma.size()) {
        cronograma[escolha - 1].concluido = true;
        cout << "Tarefa marcada como concluida!\n";
    } else {
        cout << "Opcao invalida.\n";
    }
}


void mostrarProgresso() {
    int concluidas = 0;

    for (size_t i = 0; i < cronograma.size(); i++) {
        if (cronograma[i].concluido)
            concluidas++;
    }

    float progresso = (float)concluidas / cronograma.size() * 100;

    cout << "\n===== PROGRESSO =====\n";
    cout << "Tarefas concluidas: " << concluidas << " de " << cronograma.size() << endl;
    cout << "Progresso total: " << progresso << "%\n";
}


void menu() {
    int opcao;

    do {
        cout << "\n===== SISTEMA DE CRONOGRAMA DE ESTUDOS =====\n";
        cout << "1 - Cadastrar usuario\n";
        cout << "2 - Gerar cronograma\n";
        cout << "3 - Ver cronograma\n";
        cout << "4 - Marcar tarefa como concluida\n";
        cout << "5 - Ver progresso\n";
        cout << "0 - Sair\n";

        cout << "Escolha uma opcao: ";
        cin >> opcao;
        cin.ignore();

        switch(opcao) {
            case 1:
                cadastrarUsuario();
                break;
            case 2:
                gerarCronograma();
                break;
            case 3:
                mostrarCronograma();
                break;
            case 4:
                concluirTarefa();
                break;
            case 5:
                mostrarProgresso();
                break;
            case 0:
                cout << "Encerrando sistema...\n";
                break;
            default:
                cout << "Opcao invalida!\n";
        }
    } while(opcao != 0);
}


int main() {
    carregarConteudos();
    menu();

    return 0;
}
