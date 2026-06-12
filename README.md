import javax.swing.JOptionPane;

public class Main {

    public static void main(String[] args) {

        // Produtos
        String[] produtos = {
                "Arroz",
                "Feijão",
                "Macarrão",
                "Refrigerante",
                "Chocolate"
        };

        // Preços
        double[] precos = {
                3.90,
                4.50,
                6.99,
                7.10,
                5.50
        };

        double total = 0;
        boolean cpfValido = false;

        JOptionPane.showMessageDialog(
                null,
                "===== SUPERMERCADO DO ZÉ ====="
        );

        // Clube do mercado
        String resposta = JOptionPane.showInputDialog(
                "Você possui clube do mercado? (S/N)"
        );

        // CPF
        if (resposta.equalsIgnoreCase("S")) {

            String cpf = JOptionPane.showInputDialog(
                    "Informe seu CPF:"
            );

            if (cpf.length() == 11) {

                cpfValido = true;

                JOptionPane.showMessageDialog(
                        null,
                        "CPF confirmado!\nDescontos liberados."
                );

            } else {

                JOptionPane.showMessageDialog(
                        null,
                        "CPF inválido.\nCompras sem desconto."
                );
            }

        } else {

            JOptionPane.showMessageDialog(
                    null,
                    "Compras sem desconto."
            );
        }

        // Sistema de compras
        while (true) {

            String menu = "===== PRODUTOS =====\n\n";

            for (int i = 0; i < produtos.length; i++) {

                menu += (i + 1) + " - "
                        + produtos[i]
                        + " | R$ "
                        + precos[i]
                        + "\n";
            }

            menu += "\n0 - Finalizar compra";

            String escolha = JOptionPane.showInputDialog(menu);

            int opcao = Integer.parseInt(escolha);

            if (opcao == 0) {
                break;
            }

            if (opcao >= 1 && opcao <= produtos.length) {

                String qtd = JOptionPane.showInputDialog(
                        "Quantidade:"
                );

                int quantidade = Integer.parseInt(qtd);

                double subtotal =
                        precos[opcao - 1] * quantidade;

                total += subtotal;

                JOptionPane.showMessageDialog(
                        null,
                        quantidade + "x "
                                + produtos[opcao - 1]
                                + " adicionados.\n"
                                + "Subtotal: R$ "
                                + String.format("%.2f", subtotal)
                );

            } else {

                JOptionPane.showMessageDialog(
                        null,
                        "Opção inválida."
                );
            }
        }

        // Pagamento
        String resumo = "===== PAGAMENTO =====\n\n";

        resumo += "Valor total: R$ "
                + String.format("%.2f", total)
                + "\n";

        // Desconto
        if (cpfValido) {

            double desconto = total * 0.10;

            resumo += "Desconto: R$ "
                    + String.format("%.2f", desconto)
                    + "\n";

            total -= desconto;
        }

        resumo += "Total final: R$ "
                + String.format("%.2f", total);

        JOptionPane.showMessageDialog(null, resumo);

        // Forma de pagamento
        String pagamentoStr = JOptionPane.showInputDialog(
                "Forma de pagamento:\n\n"
                        + "1 - Dinheiro\n"
                        + "2 - Cartão\n"
                        + "3 - Pix"
        );

        int pagamento = Integer.parseInt(pagamentoStr);

        switch (pagamento) {

            case 1:

                String valorStr = JOptionPane.showInputDialog(
                        "Valor recebido:"
                );

                double valorRecebido =
                        Double.parseDouble(valorStr);

                if (valorRecebido >= total) {

                    double troco =
                            valorRecebido - total;

                    JOptionPane.showMessageDialog(
                            null,
                            "Troco: R$ "
                                    + String.format("%.2f", troco)
                                    + "\nPagamento realizado!"
                    );

                } else {

                    JOptionPane.showMessageDialog(
                            null,
                            "Valor insuficiente."
                    );
                }

                break;

            case 2:

                JOptionPane.showMessageDialog(
                        null,
                        "Pagamento no cartão aprovado!"
                );

                break;

            case 3:

                JOptionPane.showMessageDialog(
                        null,
                        "Pagamento via Pix realizado!"
                );

                break;

            default:

                JOptionPane.showMessageDialog(
                        null,
                        "Forma de pagamento inválida."
                );
        }

        JOptionPane.showMessageDialog(
                null,
                "Obrigado pela preferência!"
        );
    }
}
