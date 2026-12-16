# Roteiro da apresentação final - Rumo

**Duração total prevista: 10 minutos.** Os nomes do grupo e as medições marcadas entre colchetes precisam ser preenchidos pela equipe. Não há números de profiling no material de origem.

## 1. Introdução e contexto - 1 minuto

### Slide 1 - Rumo: estude com direção (15 s)

“Olá. Nós somos [nomes dos integrantes] e vamos apresentar o Rumo, um protótipo mobile-first que organiza uma trilha de estudos e ajuda o estudante a acompanhar seu progresso.”

### Slide 2 - O problema é manter o estudo organizado (45 s)

“O problema que escolhemos é a dificuldade de transformar matérias e tópicos em uma rotina que o estudante consiga acompanhar. O Rumo reúne matérias, tópicos concluídos, foco, flashcards e progresso em um só lugar. O gargalo que merece atenção neste protótipo é manter a interface responsiva enquanto o estado local e as listas crescem. O tamanho testado até agora não representa uma base grande; por isso, vamos separar o que já existe do que ainda precisa ser medido.”

## 2. Stack tecnológica e arquitetura - 1 minuto e 30 segundos

### Slide 3 - A entrega atual é um protótipo web (45 s)

“A versão entregue é uma página HTML com uma aplicação React compilada embutida, Tailwind CSS carregado por CDN e persistência no localStorage do navegador. A interface foi pensada primeiro para telas pequenas. Não é um aplicativo Android ou iOS nativo, e ainda não tem backend. O primeiro carregamento depende da rede para buscar CSS e fonte; após o carregamento, o estado de estudo é local.”

### Slide 4 - O estado e as telas vivem no cliente (45 s)

“O ponto de entrada React monta o app em uma raiz. Um provedor mantém o estado de estudo e o disponibiliza às telas por contexto. O navegador armazena o estado localmente. A API Web Crypto é chamada de forma assíncrona para o hash demonstrativo de senha. Essa arquitetura é suficiente para um protótipo, mas autenticação, controle de acesso e sincronização precisam migrar para serviços confiáveis antes de qualquer uso real.”

## 3. Demonstração prática - 2 minutos

### Slide 5 - Caminho feliz: organizar a trilha (1 min)

“Na demonstração, vamos entrar com uma conta de exemplo, abrir a tela inicial e mostrar matérias e tópicos. Em seguida, vamos concluir um tópico e mostrar como o progresso e a pontuação mudam. As contas e os dados são exemplos locais do protótipo.”

**Demonstração ao vivo:** abrir `index.html`; entrar com a conta de demonstração; navegar por Início e Trilha; marcar um tópico como concluído.

### Slide 6 - Caminho feliz: foco e revisão (1 min)

“Agora vamos iniciar uma sessão de foco associada a um tópico, abrir os flashcards e mostrar o nível, a ofensiva e a meta semanal. O objetivo é percorrer as principais tarefas sem pausas e observar a resposta do protótipo no aparelho. Não vamos apresentar uma taxa de quadros sem fazer uma captura com ferramenta de profiling.”

**Demonstração ao vivo:** iniciar o cronômetro; abrir Flashcards; mostrar XP e meta; opcionalmente abrir tema escuro e o DRS embutido.

## 4. Mergulho técnico: otimizações e limites - 3 minutos e 30 segundos

### Slide 7 - A operação de hash usa a API assíncrona do navegador (1 min e 10 s)

“O primeiro ponto técnico é o uso de `crypto.subtle.digest`, chamado com `await`, para a rotina de hash demonstrativa. Isso mantém a chamada assíncrona e evita executar o cálculo de forma síncrona no fluxo de JavaScript. A carga é pequena e ainda não medimos o impacto em fluidez. Também é importante dizer que SHA-256 não é indicado para proteger senhas em produção; a demonstração não substitui autenticação de servidor.”

### Slide 8 - Os dados de estudo ficam no aparelho (1 min e 10 s)

“O segundo ponto é a persistência local em `localStorage`. As ações de estudo não precisam esperar uma requisição ao servidor, e o usuário consegue continuar com os dados locais depois que os recursos iniciais carregam. O estado é serializado como JSON e salvo quando muda; por isso, operações síncronas e volumes grandes podem aumentar o trabalho da interface. Uma evolução é medir esse custo e avaliar gravação agrupada ou armazenamento estruturado.”

### Slide 9 - A próxima otimização precisa acompanhar o volume (1 min e 10 s)

“O terceiro ponto é uma próxima etapa, ainda não implementada: paginação ou renderização virtual para a lista administrativa, combinada com busca com atraso curto. Isso só deve ser adotado se medições com mais usuários mostrarem custo de renderização. O protótipo atual não comprova reciclagem de listas, lazy loading, cache de imagens, uso de Workers para tarefas pesadas nem prevenção de vazamentos de memória.”

## 5. Métricas e profiling - 1 minuto e 30 segundos

### Slide 10 - As métricas ainda precisam ser coletadas

“Não temos resultados de antes e depois, então não vamos apresentar números estimados. Para fechar essa avaliação, vamos registrar cinco aberturas a frio no mesmo aparelho e na mesma rede; gravar uma sessão de navegação no Chrome DevTools; coletar tempo de carregamento, long tasks e memória; e repetir as medições depois de implementar uma otimização. Vamos anotar modelo do aparelho, navegador, versão, tamanho dos dados e ferramenta usada. Os valores finais serão: cold start mediano [preencher], long tasks [preencher], memória [preencher].”

## 6. Lições aprendidas e encerramento - 30 segundos

### Slide 11 - Próximo passo: medir e proteger os dados

“O principal aprendizado foi que uma interface responsiva e dados locais ajudam a montar um protótipo simples, mas não provam desempenho em escala nem segurança. O próximo passo é medir com dados maiores e substituir a autenticação local por um serviço seguro. Obrigado.”

## Antes de apresentar

- Substituir `[nomes dos integrantes]` pelos nomes confirmados da equipe.
- Coletar valores reais para os campos entre colchetes e indicar dispositivo, navegador e ferramenta.
- Se houver mudança no protótipo, registrar uma medição antes e outra depois usando as mesmas condições.
- Confirmar no aparelho que o caminho da demonstração funciona e que os dados de demonstração estão preparados.
- O PDF pede que um integrante preencha o formulário da disciplina: https://forms.gle/VEdkCR5xLLe9Qf7a8. A equipe deve fazer esse envio.

