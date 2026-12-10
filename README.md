# BlueOrange Sport — Engenharia de Software (PUCRS)

Projeto acadêmico desenvolvido na disciplina de **Engenharia de Software (PUCRS)**, por **Gustavo Alves Garcia**, para a plataforma de e-commerce esportivo **BlueOrange Sport**. O trabalho abrange definição de processo, análise de requisitos, *user stories* com critérios de aceite, protótipos de alta fidelidade no Figma e arquitetura de software.

## Processo adotado

- **Modelo iterativo e incremental:** Escolhido para entregar funcionalidades essenciais em ciclos curtos, validar requisitos na prática, atualizar o catálogo e a interface de forma contínua e evitar o atraso de um ciclo cascata rígido.

## Requisitos e User Stories

- **Requisitos Funcionais (`RF 01` a `RF 10`):** Cadastro de clientes, autenticação e recuperação de senha, catálogo e busca por categoria, carrinho de compras, cálculo de frete e prazo por CEP, pagamentos (cartão de crédito/débito e PIX com QR Code e código copia e cola), relatórios gerenciais em PDF, notificações automáticas por e-mail, gestão de produtos e estoque e histórico/acompanhamento de pedidos.
- **Requisitos Não Funcionais (`RNF 01` a `RNF 10`):** Desempenho em buscas e filtros, separação de acesso entre clientes e administradores, capacidade para até 2.000 usuários simultâneos, exportação de relatórios em PDF padrão, segurança com HTTPS/criptografia/gateway certificado, disponibilidade de 99,5%, usabilidade no painel administrativo e no checkout, conformidade com a LGPD e portabilidade para Android (11+) e iOS (15+).
- **User Stories (`US 01` a `US 10`):** Dez histórias de usuário derivadas dos requisitos funcionais, cada uma com critérios de aceite definidos.

## Arquitetura de software

A solução segue uma arquitetura **Cliente-Servidor em 4 camadas**, integrada ao padrão **MVC** e à comunicação via **API RESTful (`HTTPS/JSON`)**:

1. **Camada de Apresentação (Cliente/View):** Aplicativo mobile (`iOS/Android`) para clientes e painel web administrativo (`Desktop`).
2. **Camada de Comunicação:** `API RESTful Gateway` para roteamento, segurança e validação de dados em `HTTPS/JSON`.
3. **Camada de Negócio / Aplicação (Servidor — Controller e Model):** Autenticação, catálogo e gestão de estoque, carrinho/frete/pagamentos e relatórios gerenciais e vendas.
4. **Camada de Dados e Serviços Externos:** Banco de dados relacional (`SQL`) e gateways externos (API PIX, cálculo de CEP e envio de e-mail/notificações).

![Arquitetura BlueOrange Sport](11-arquitetura-sistema.png)

## Protótipos e links

- **Diagrama de arquitetura no Figma:** https://www.figma.com/design/bp6tu97DK9pdCNPNnr0PEu/Sem-t%C3%ADtulo?node-id=0-1&t=GRjcHczONeIo1CTm-1
- **Protótipo de alta fidelidade no Figma (`BlueOrangeSport`):** https://www.figma.com/design/bZ3BJCkQUDIl8w5OE6O0tb/BlueOrangeSport?node-id=0-1&p=f&t=OMi0g0g0qEAsA2VP-0

## Arquivos no repositório

- `Fase2-Engenharia-de-Software.pdf`: Documento completo da entrega da disciplina (Fase 1 e Fase 2).
- Capturas de tela: Telas do fluxo do cliente no aplicativo mobile e do painel administrativo.
