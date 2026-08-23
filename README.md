# mecaniQA-recife
import java.util.Scanner;

public class MecaniQAApplication {

    private static final Peca[] pecas = new Peca[100];
    private static final Servico[] servicos = new Servico[50];

    private static int proximoCodigo = 1;

    private static final Scanner scanner = new Scanner(System.in);

    public static void main(String[] args) {

        int opcao;

        do {
            exibirMenuPrincipal();
            opcao = lerInteiro("Escolha uma opção: ");

            switch (opcao) {
                case 1 -> cadastrarPeca();
                case 2 -> listarPecas();
                case 3 -> buscarPeca();
                case 4 -> atualizarPeca();
                case 5 -> removerPeca();

                case 6 -> cadastrarServico();
                case 7 -> listarServicos();
                case 8 -> buscarServico();
                case 9 -> atualizarServico();
                case 10 -> removerServico();

                case 0 -> System.out.println("\nSistema encerrado.");
                default -> System.out.println("\nOpção inválida.");
            }

            if (opcao != 0) {
                pausar();
            }

        } while (opcao != 0);

        scanner.close();
    }

    private static void exibirMenuPrincipal() {

        System.out.println("\n==========================================");
        System.out.println("       SISTEMA DE GERENCIAMENTO");
        System.out.println("==========================================");
        System.out.println("1  - Cadastrar peça");
        System.out.println("2  - Listar peças");
        System.out.println("3  - Buscar peça");
        System.out.println("4  - Atualizar peça");
        System.out.println("5  - Remover peça");
        System.out.println("------------------------------------------");
        System.out.println("6  - Cadastrar serviço");
        System.out.println("7  - Listar serviços");
        System.out.println("8  - Buscar serviço");
        System.out.println("9  - Atualizar serviço");
        System.out.println("10 - Remover serviço");
        System.out.println("------------------------------------------");
        System.out.println("0  - Sair");
        System.out.println("==========================================");
    }

    
    private static void cadastrarPeca() {

        System.out.println("\n========== CADASTRAR PEÇA ==========");

        if (buscarPrimeiroEspacoPeca() == -1) {
            System.out.println("Não há espaço para cadastrar novas peças.");
            return;
        }

        int codigo = proximoCodigo++;

        System.out.println("Código gerado automaticamente: " + codigo);

        String nome = lerTexto("Nome da peça: ");
        String fabricante = lerTexto("Fabricante: ");
        int quantidade = lerInteiroNaoNegativo("Quantidade em estoque: ");
        double precoCusto = lerDoubleNaoNegativo("Preço de custo: R$ ");
        double precoVenda = lerDoubleNaoNegativo("Preço de venda: R$ ");

        Peca novaPeca = new Peca(
                codigo,
                nome,
                fabricante,
                quantidade,
                precoCusto,
                precoVenda
        );

        int indice = buscarPrimeiroEspacoPeca();

        pecas[indice] = novaPeca;

        System.out.println("\nPeça cadastrada com sucesso!");
    }

    private static void listarPecas() {

        System.out.println("\n========== LISTA DE PEÇAS ==========");

        boolean encontrou = false;

        for (int i = 0; i < pecas.length; i++) {

            if (pecas[i] != null) {
                System.out.println("\nÍndice: " + i);
                System.out.println(pecas[i]);
                encontrou = true;
            }
        }

        if (!encontrou) {
            System.out.println("Nenhuma peça cadastrada.");
        }
    }

    private static int buscarPecaPorCodigo(int codigo) {

        for (int i = 0; i < pecas.length; i++) {

            if (pecas[i] != null &&
                    pecas[i].getCodigo() == codigo) {

                return i;
            }
        }

        return -1;
    }

    private static void buscarPeca() {

        System.out.println("\n========== BUSCAR PEÇA ==========");

        int codigo = lerInteiro("Digite o código da peça: ");

        int indice = buscarPecaPorCodigo(codigo);

        if (indice == -1) {
            System.out.println("Peça não encontrada.");
        } else {
            System.out.println("\nPeça encontrada no índice " + indice + ":");
            System.out.println(pecas[indice]);
        }
    }

    private static void atualizarPeca() {

        System.out.println("\n========== ATUALIZAR PEÇA ==========");

        int codigo = lerInteiro("Digite o código da peça: ");

        int indice = buscarPecaPorCodigo(codigo);

        if (indice == -1) {
            System.out.println("Peça não encontrada.");
            return;
        }

        Peca peca = pecas[indice];

        System.out.println("\nPeça atual:");
        System.out.println(peca);

        System.out.println("\nDigite os novos dados:");

        String nome = lerTexto("Novo nome: ");
        String fabricante = lerTexto("Novo fabricante: ");
        int quantidade = lerInteiroNaoNegativo("Nova quantidade em estoque: ");
        double precoCusto = lerDoubleNaoNegativo("Novo preço de custo: R$ ");
        double precoVenda = lerDoubleNaoNegativo("Novo preço de venda: R$ ");

        peca.setNome(nome);
        peca.setFabricante(fabricante);
        peca.setQuantidadeEstoque(quantidade);
        peca.setPrecoCusto(precoCusto);
        peca.setPrecoVenda(precoVenda);

        System.out.println("\nPeça atualizada com sucesso!");
    }

    private static void removerPeca() {

        System.out.println("\n========== REMOVER PEÇA ==========");

        int codigo = lerInteiro("Digite o código da peça: ");

        int indice = buscarPecaPorCodigo(codigo);

        if (indice == -1) {
            System.out.println("Peça não encontrada.");
            return;
        }

        System.out.println("\nPeça encontrada:");
        System.out.println(pecas[indice]);

        String confirmacao = lerTexto("Deseja realmente remover? (S/N): ");

        if (!confirmacao.equalsIgnoreCase("S")) {
            System.out.println("Remoção cancelada.");
            return;
        }

        for (int i = indice; i < pecas.length - 1; i++) {
            pecas[i] = pecas[i + 1];
        }

        pecas[pecas.length - 1] = null;

        System.out.println("Peça removida com sucesso!");
    }

    private static int buscarPrimeiroEspacoPeca() {

        for (int i = 0; i < pecas.length; i++) {

            if (pecas[i] == null) {
                return i;
            }
        }

        return -1;
    }

    
    private static void cadastrarServico() {

        System.out.println("\n========== CADASTRAR SERVIÇO ==========");

        if (buscarPrimeiroEspacoServico() == -1) {
            System.out.println("Não há espaço para cadastrar novos serviços.");
            return;
        }

        int codigo = proximoCodigo++;

        System.out.println("Código gerado automaticamente: " + codigo);

        String nome = lerTexto("Nome do serviço: ");
        String descricao = lerTexto("Descrição: ");
        int tempo = lerInteiroNaoNegativo("Tempo estimado em minutos: ");
        double valorMaoDeObra =
                lerDoubleNaoNegativo("Valor da mão de obra: R$ ");

        Servico novoServico = new Servico(
                codigo,
                nome,
                descricao,
                tempo,
                valorMaoDeObra
        );

        int indice = buscarPrimeiroEspacoServico();

        servicos[indice] = novoServico;

        System.out.println("\nServiço cadastrado com sucesso!");
    }

    private static void listarServicos() {

        System.out.println("\n========== LISTA DE SERVIÇOS ==========");

        boolean encontrou = false;

        for (int i = 0; i < servicos.length; i++) {

            if (servicos[i] != null) {
                System.out.println("\nÍndice: " + i);
                System.out.println(servicos[i]);
                encontrou = true;
            }
        }

        if (!encontrou) {
            System.out.println("Nenhum serviço cadastrado.");
        }
    }

    private static int buscarServicoPorCodigo(int codigo) {

        for (int i = 0; i < servicos.length; i++) {

            if (servicos[i] != null &&
                    servicos[i].getCodigo() == codigo) {

                return i;
            }
        }

        return -1;
    }

    private static void buscarServico() {

        System.out.println("\n========== BUSCAR SERVIÇO ==========");

        int codigo = lerInteiro("Digite o código do serviço: ");

        int indice = buscarServicoPorCodigo(codigo);

        if (indice == -1) {
            System.out.println("Serviço não encontrado.");
        } else {
            System.out.println("\nServiço encontrado no índice " + indice + ":");
            System.out.println(servicos[indice]);
        }
    }

    private static void atualizarServico() {

        System.out.println("\n========== ATUALIZAR SERVIÇO ==========");

        int codigo = lerInteiro("Digite o código do serviço: ");

        int indice = buscarServicoPorCodigo(codigo);

        if (indice == -1) {
            System.out.println("Serviço não encontrado.");
            return;
        }

        Servico servico = servicos[indice];

        System.out.println("\nServiço atual:");
        System.out.println(servico);

        System.out.println("\nDigite os novos dados:");

        String nome = lerTexto("Novo nome: ");
        String descricao = lerTexto("Nova descrição: ");
        int tempo = lerInteiroNaoNegativo(
                "Novo tempo estimado em minutos: "
        );
        double valorMaoDeObra =
                lerDoubleNaoNegativo("Novo valor da mão de obra: R$ ");

        servico.setNome(nome);
        servico.setDescricao(descricao);
        servico.setTempoEstimado(tempo);
        servico.setValorMaoDeObra(valorMaoDeObra);

        System.out.println("\nServiço atualizado com sucesso!");
    }

    private static void removerServico() {

        System.out.println("\n========== REMOVER SERVIÇO ==========");

        int codigo = lerInteiro("Digite o código do serviço: ");

        int indice = buscarServicoPorCodigo(codigo);

        if (indice == -1) {
            System.out.println("Serviço não encontrado.");
            return;
        }

        System.out.println("\nServiço encontrado:");
        System.out.println(servicos[indice]);

        String confirmacao = lerTexto("Deseja realmente remover? (S/N): ");

        if (!confirmacao.equalsIgnoreCase("S")) {
            System.out.println("Remoção cancelada.");
            return;
        }

        for (int i = indice; i < servicos.length - 1; i++) {
            servicos[i] = servicos[i + 1];
        }

        servicos[servicos.length - 1] = null;

        System.out.println("Serviço removido com sucesso!");
    }

    private static int buscarPrimeiroEspacoServico() {

        for (int i = 0; i < servicos.length; i++) {

            if (servicos[i] == null) {
                return i;
            }
        }

        return -1;
    }

    private static int lerInteiro(String mensagem) {

        while (true) {

            try {
                System.out.print(mensagem);
                return Integer.parseInt(scanner.nextLine());

            } catch (NumberFormatException e) {
                System.out.println(
                        "Digite um número inteiro válido."
                );
            }
        }
    }

    private static int lerInteiroNaoNegativo(String mensagem) {

        while (true) {

            int valor = lerInteiro(mensagem);

            if (valor >= 0) {
                return valor;
            }

            System.out.println("O valor não pode ser negativo.");
        }
    }

    private static double lerDoubleNaoNegativo(String mensagem) {

        while (true) {

            try {
                System.out.print(mensagem);

                String entrada = scanner.nextLine()
                        .trim()
                        .replace(",", ".");

                double valor = Double.parseDouble(entrada);

                if (valor >= 0) {
                    return valor;
                }

                System.out.println("O valor não pode ser negativo.");

            } catch (NumberFormatException e) {
                System.out.println(
                        "Digite um número válido. Exemplo: 150.50"
                );
            }
        }
    }

    private static String lerTexto(String mensagem) {

        while (true) {

            System.out.print(mensagem);
            String texto = scanner.nextLine().trim();

            if (!texto.isEmpty()) {
                return texto;
            }

            System.out.println("Este campo não pode ficar vazio.");
        }
    }

    private static void pausar() {

        System.out.println("\nPressione ENTER para continuar...");
        scanner.nextLine();
    }

    static class Peca {

        private final int codigo;
        private String nome;
        private String fabricante;
        private int quantidadeEstoque;
        private double precoCusto;
        private double precoVenda;

        public Peca(
                int codigo,
                String nome,
                String fabricante,
                int quantidadeEstoque,
                double precoCusto,
                double precoVenda) {

            this.codigo = codigo;
            this.nome = nome;
            this.fabricante = fabricante;
            this.quantidadeEstoque = quantidadeEstoque;
            this.precoCusto = precoCusto;
            this.precoVenda = precoVenda;
        }

        public int getCodigo() {
            return codigo;
        }

        public String getNome() {
            return nome;
        }

        public String getFabricante() {
            return fabricante;
        }

        public int getQuantidadeEstoque() {
            return quantidadeEstoque;
        }

        public double getPrecoCusto() {
            return precoCusto;
        }

        public double getPrecoVenda() {
            return precoVenda;
        }

        public void setNome(String nome) {
            this.nome = nome;
        }

        public void setFabricante(String fabricante) {
            this.fabricante = fabricante;
        }

        public void setQuantidadeEstoque(int quantidadeEstoque) {
            this.quantidadeEstoque = quantidadeEstoque;
        }

        public void setPrecoCusto(double precoCusto) {
            this.precoCusto = precoCusto;
        }

        public void setPrecoVenda(double precoVenda) {
            this.precoVenda = precoVenda;
        }

        @Override
        public String toString() {

            return "Código: " + codigo
                    + " | Nome: " + nome
                    + " | Fabricante: " + fabricante
                    + " | Estoque: " + quantidadeEstoque
                    + " | Custo: R$ "
                    + String.format("%.2f", precoCusto)
                    + " | Venda: R$ "
                    + String.format("%.2f", precoVenda);
        }
    }

    static class Servico {

        private final int codigo;
        private String nome;
        private String descricao;
        private int tempoEstimado;
        private double valorMaoDeObra;

        public Servico(
                int codigo,
                String nome,
                String descricao,
                int tempoEstimado,
                double valorMaoDeObra) {

            this.codigo = codigo;
            this.nome = nome;
            this.descricao = descricao;
            this.tempoEstimado = tempoEstimado;
            this.valorMaoDeObra = valorMaoDeObra;
        }

        public int getCodigo() {
            return codigo;
        }

        public String getNome() {
            return nome;
        }

        public String getDescricao() {
            return descricao;
        }

        public int getTempoEstimado() {
            return tempoEstimado;
        }

        public double getValorMaoDeObra() {
            return valorMaoDeObra;
        }

        public void setNome(String nome) {
            this.nome = nome;
        }

        public void setDescricao(String descricao) {
            this.descricao = descricao;
        }

        public void setTempoEstimado(int tempoEstimado) {
            this.tempoEstimado = tempoEstimado;
        }

        public void setValorMaoDeObra(double valorMaoDeObra) {
            this.valorMaoDeObra = valorMaoDeObra;
        }

        @Override
        public String toString() {

            return "Código: " + codigo
                    + " | Nome: " + nome
                    + " | Descrição: " + descricao
                    + " | Tempo: " + tempoEstimado + " minutos"
                    + " | Mão de obra: R$ "
                    + String.format("%.2f", valorMaoDeObra);
        }
    }
}
