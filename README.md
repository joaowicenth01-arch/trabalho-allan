# Rumo - trilha de estudos

Protótipo web mobile-first para organizar matérias e tópicos, acompanhar estudos, usar foco Pomodoro, revisar flashcards e ver indicadores de progresso.

## Executar

Abra `index.html` em um navegador moderno. O protótipo é um arquivo HTML único, sem etapa de compilação. Na primeira abertura, precisa carregar Tailwind CSS e a fonte Inter por CDN. O estado do app é salvo no `localStorage` do navegador.

## Apresentação final

`apresentacao.html` contém uma apresentação navegável de 10 minutos, estruturada segundo o roteiro da disciplina. Use as setas ou a barra de espaço para avançar; `Home` e `End` vão ao início e ao fim. A versão de impressão pode ser salva pelo navegador. O roteiro de fala e a lista de dados a coletar estão em `docs/roteiro-apresentacao.md`.

## Escopo e limitações conhecidos

- É um protótipo web executado no navegador; este repositório não contém um pacote Android ou iOS nativo.
- O login, o perfil de administrador e os dados são simulados no cliente. Não use dados reais nem publique informações pessoais.
- O protótipo inclui contas de demonstração no próprio HTML. Elas servem apenas para demonstração local e não são credenciais de produção.
- A senha demonstrativa usa SHA-256 no navegador. SHA-256 não é um algoritmo adequado para armazenamento de senhas em produção; um produto real precisa de autenticação no servidor e hash específico para senhas.
- Não há resultados de profiling medidos neste repositório. A apresentação deixa campos de medição para preencher após coletar dados em um aparelho e registrar as ferramentas usadas.
- A interface depende de CDN no primeiro carregamento; portanto, o protótipo não comprova cold start, FPS, consumo de memória ou funcionamento sem rede no primeiro acesso.

## Estrutura

- `index.html`: protótipo Rumo fornecido pela equipe.
- `apresentacao.html`: slides da apresentação.
- `docs/roteiro-apresentacao.md`: fala sugerida, tempos, verificações e dados a coletar.

