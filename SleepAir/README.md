# SleepAir 🌙

Protótipo de um app que grava o som da noite, estima o ronco e orienta a pessoa a procurar ajuda médica.

**[Testar no navegador](https://SEU-USUARIO.github.io/sleepair/)**

> **Aviso:** o SleepAir não é um dispositivo médico e não faz diagnóstico. A análise é experimental, não foi validada clinicamente e foi testada apenas com sons artificiais. A apneia do sono só pode ser confirmada por um médico, com exame do sono.

## O problema
Muita gente ronca sem saber se isso pode indicar apneia do sono, nem onde buscar ajuda.

## A ideia
Um primeiro passo simples: registrar o som da noite, responder a um questionário e receber uma orientação para procurar um profissional.

## Funções
- Gravação ao vivo ou análise de um áudio já gravado
- Estimativa de roncos e de pausas de 10 segundos ou mais
- Pré-avaliação com o questionário STOP-Bang
- Orientações sobre quem procurar e resumo para a consulta
- Histórico, gráficos, meta de sono e exercício de respiração

## Telas
| Início | Painel | Resultado |
|---|---|---|
| ![Início](docs/telas/inicio.png) | ![Painel](docs/telas/painel.png) | ![Resultado](docs/telas/resultado.png) |

| Pré-avaliação | Ajuda | Perfil |
|---|---|---|
| ![Pré-avaliação](docs/telas/quiz.png) | ![Ajuda](docs/telas/ajuda.png) | ![Perfil](docs/telas/perfil.png) |

## Como funciona a análise
O app mede o volume na faixa de frequência do ronco, procura sons que se repetem no ritmo da respiração e marca silêncios longos entre eles. Outros ruídos podem ser confundidos com ronco.

## Privacidade
O som é analisado no próprio aparelho e não é enviado a servidores. Os trechos gravados somem ao fechar o app. O login é simulado: não use uma senha real.

## Tecnologias
HTML, CSS, JavaScript (Web Audio API) e Java (WebView no Android). Design no Figma.

## Como rodar
- **Navegador:** publique a pasta `docs` no GitHub Pages. O microfone precisa de um endereço https.
- **Android:** abra a pasta `android` no Android Studio e gere o APK pelo menu *Build*.

## Próximos passos
- Testar com gravações reais e comparar com exames do sono
- Acompanhamento de um profissional de saúde na validação
- Gravação com a tela desligada

## Créditos
STOP-Bang: questionário desenvolvido por Frances Chung e colaboradores (University Health Network). Protegido por direitos autorais; o uso em um produto real exige autorização.

**[Seu nome]** — [seu papel: ideia, design no Figma etc.]

Desenvolvido com auxílio de IA (Claude).
