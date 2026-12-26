# Diário de Bordo

Protótipo de aplicativo para o diário e o checklist das máquinas da fazenda. O operador escaneia o QR code da máquina, lança o diário com o horímetro, e o gerente acompanha a frota e as revisões num painel.

**Acesse:** https://joaopavila120.github.io/diario-de-bordo/

## O que tem

**Login**
- Cada pessoa entra com o próprio CPF. No primeiro acesso cria a senha e aceita os termos de uso.
- Para testar: operador 529.982.247-25 e gerente 111.444.777-35 (dados de exemplo). A senha é de 4 números.

**Operador (celular)**
- Início com "Olá", leitura de QR code e lista de máquinas.
- **Diário**: horímetro e a lista diária de cada máquina (óleo, água, pneus, graxa e o resto do arquivo).
- **Checklist pré-safra** da colheitadeira: revisão completa 30 dias antes da colheita.
- **Revisões** de 250, 500 e 1000 h (no caminhão, por km), cada uma com o seu checklist, mais óleo e filtros usados.
- Alerta de revisão pelo horímetro: avisa quantas horas faltam para a próxima troca.
- **Assinatura**: antes de enviar, o operador declara que conferiu a máquina e assina com a senha (registra nome, CPF, data, hora, aparelho e código).
- **Manutenção fora de hora**: troca de pneu, mangueira, bateria… com horímetro, data, peça, código, fornecedor e valor.
- **Agenda do gerente**: o operador vê o que foi agendado, o recado e se a máquina está parada.

**Gerente (painel)**
- Visão geral, máquinas, diários e checklists recebidos e revisões a fazer.
- Adicionar e excluir veículos e gerar a etiqueta com QR code.
- Adicionar revisões (só marcar, número ou texto) e itens ao diário e ao checklist de cada máquina.
- **Agenda**: agendar lavagem, graxa, troca de peça ou conserto, com recado para o operador. Um problema apontado no checklist vira agendamento com um toque.
- **Manutenções**: gasto por máquina e quais peças cada máquina usa e de qual fornecedor.
- **Equipe**: cadastrar operadores, mecânicos e gerentes pelo CPF.

**Sem internet**
- Depois do primeiro acesso, o app abre e salva sem sinal. O que for lançado offline fica na fila e é enviado quando o sinal volta.
- No celular, dá para instalar na tela inicial: no Chrome, menu ⋮ → "Instalar app"; no iPhone, Compartilhar → "Adicionar à Tela de Início".

## Design acessível (celular do operador)

Feito para quem lê pouco, usa luva e trabalha no sol:
- **Uma pergunta por tela**, com três botões grandes: ✓ Está bom, ! Precisa olhar, ✕ Com problema.
- **Ícone + palavra em todo botão**; a cor nunca aparece sozinha. Cada pergunta tem um desenho do que conferir.
- **Botão "Ouvir"** lê a pergunta em voz alta e **"Falar"** escreve o problema pelo microfone.
- **Teclado de números grande** para CPF, horímetro e senha. Senha de 4 números, como a do cartão do banco.
- **Botões com 64 a 96 px** (a regra WCAG 2.2 pede no mínimo 24 px), fonte Atkinson Hyperlegible e tema claro de alto contraste.
- Frases curtas do dia a dia ("sinal", "relógio de horas") e sempre um botão **Voltar**.

## Como publicar no GitHub Pages

1. Envie os arquivos desta pasta para a branch `main` do repositório.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e clique em **Save**.
4. Em 1 ou 2 minutos o site fica no ar em https://joaopavila120.github.io/diario-de-bordo/

## Etiquetas QR

Cada etiqueta abre o app direto na máquina, por exemplo `https://joaopavila120.github.io/diario-de-bordo/#tra-01`. Baixe as etiquetas no painel do gerente, em **Etiquetas QR** ou na tela de cada máquina.

## Limitações do protótipo

- Os dados ficam no navegador de cada aparelho. O celular do operador e o painel do gerente não se sincronizam entre si; para demonstrar, use as abas **Operador** e **Gerente** no mesmo aparelho.
- Os checklists vêm do arquivo "Checklists de Revisão – Máquinas da Fazenda": trator, retroescavadeira, colheitadeira, pulverizador, caminhão e empilhadeira. Leituras e histórico de revisões são dados de exemplo. O botão **Reiniciar demonstração** apaga os testes, inclusive senhas, e volta ao começo.
- O aviso no WhatsApp do gerente é só indicado na tela, não é enviado.

## Arquivos

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O app inteiro (telas, estilos e lógica) |
| `sw.js` | Guarda o app no aparelho para funcionar sem internet |
| `manifest.webmanifest` | Nome, cores e ícones para instalar na tela inicial |
| `icons/` | Ícones do app |
