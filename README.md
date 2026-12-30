# Diárias da Dani

App de celular para controlar as diárias da Dani na Casa do Lago.

- **A Dani** lança cada dia trabalhado. O valor entra sozinho: R$ 250 de segunda a sexta e R$ 300 no sábado, no domingo e nos feriados.
- **O Marcos** aprova ou recusa cada diária e registra os pagamentos (Pix por padrão).
- Abas: Início, Lançar, Calendário, Pagamentos (Histórico para a Dani) e Ajustes. Extrato em PDF ou CSV e resumo para copiar no WhatsApp.

## Onde ficam os dados

Este repositório tem só o código, publicado pelo GitHub Pages. Os dados ficam no arquivo `dados.json` do repositório **privado** `marcosmm-glitch/diarias-dani-dados`, gravado pela API do GitHub. Cada alteração vira um commit, então todo o histórico fica guardado.

Cada aparelho precisa de um token *fine-grained* do GitHub com acesso apenas ao repositório `diarias-dani-dados` e permissão **Contents: Read and write**. O token fica guardado só no navegador daquele aparelho (Ajustes > Banco de dados no GitHub).

O perfil do Marcos é protegido por PIN dentro do app. O PIN impede a troca de perfil pelo app, mas o token da Dani tecnicamente consegue gravar no repositório de dados; o histórico de commits mostra qualquer alteração.

É independente do app de horas extras do Jean: não compartilha código nem dados.
