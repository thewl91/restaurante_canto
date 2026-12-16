# Caixa do Restaurante — Canto do Sabor

Programa de caixa rápido para restaurante: o atendente registra a venda
tocando nos produtos grandes com foto (cada toque soma 1, botão − no
canto diminui), o total aparece na tela, pedidos podem ficar em espera
e finalizam sozinhos depois de 1 minuto parados (com opção de pausar a
venda e parar o timer). Cada venda guarda dia e horário.

- **Dono** entra com e-mail e senha (Firebase Authentication, com
  recuperação de senha por e-mail) e acessa relatórios, cadastro de
  produtos e ajustes.
- **Atendente** entra com o PIN do caixa (guardado no banco só como
  hash com salt — nenhuma senha fica no código).
- Dados no Firebase Realtime Database (projeto `golagolwl`), caminho
  `/caixa/*` (publico, config, produtos, vendas, fechamentos).
- Fechamento do dia gera relatório em texto para copiar/WhatsApp, com
  horário de fechamento automático opcional.
- Sem internet, abre em modo local neste aparelho (dados não sincronizam).

Primeira abertura: criar e-mail/senha do dono + PIN do caixa.
Pré-requisitos no console do Firebase: ativar Authentication
"E-mail/senha" e "Anônimo" e acrescentar as regras de `/caixa`
(ver `firebase-rules-caixa.txt`).
