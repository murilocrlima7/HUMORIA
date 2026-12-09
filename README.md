# HUMORIA: app de bem-estar focado no apoio ao autoconhecimento

Estudante: Murilo César Rodrigues Lima

Graduação: Engenharia de Computação - PUC Minas

Disciplina: Trabalho Interdisciplinar II: Sistemas Inteligentes

Professor: Sandro Jerônimo

## Serviços de Inteligência Artificial utilizados
O HumorIA utiliza três serviços externos de inteligência artificial, responsáveis por diferentes funcionalidades da aplicação:

**1. Google Gemini - Geração de texto (LLM)**

O modelo Gemini é responsável pela geração de textos a partir das informações fornecidas pelo usuário. Na funcionalidade de análise de fotografias, por exemplo, recebe as características identificadas pelo Azure Vision e utiliza essas informações para formular uma pergunta de reflexão relacionada à imagem. Também é utilizado para processar os relatos e gerar respostas e sugestões de bem-estar.

Para utilizá-lo, é necessário obter uma chave de API por meio do [Google AI Studio](https://aistudio.google.com/). Essa chave deverá ser inserida no campo correspondente à API do Gemini, disponível na aplicação.

**2. Microsoft Azure Vision - Visão computacional para a análise de imagens**

Por sua vez, o Azure Vision é utilizado para realizar a análise de imagens por meio de recursos de visão computacional. No HumorIA, o serviço identifica características e elementos presentes nas fotografias, retornando etiquetas (*tags*) que descrevem o conteúdo visual. Essas informações são posteriormente encaminhadas ao Gemini para a elaboração de uma pergunta de reflexão.

Para configurar o serviço, é necessário criar um recurso de visão computacional no [Microsoft Azure](https://portal.azure.com/). Após a criação, devem ser obtidos a chave de acesso (*API Key*) e o endpoint do recurso, ambos disponibilizados no portal. Essas informações devem ser preenchidas nos campos correspondentes da aplicação.

**3. Microsoft Azure Speech - Reconhecimento de fala**

O Azure Speech é responsável por converter a fala do usuário em texto, permitindo que os relatos emocionais sejam registrados por meio do microfone, sem a necessidade de digitação manual. A transcrição é realizada em pt-BR, e o texto reconhecido é encaminhado para o processamento pelo Gemini.

Para utilizar esse recurso, é necessário criar um recurso do Azure Speech no [Microsoft Azure](https://portal.azure.com/). Após a criação, devem ser informados a chave de acesso e a região correspondente ao recurso, disponíveis no próprio portal.


## Utilização de Inteligência Artificial no Desenvolvimento

O desenvolvimento do HumorIA ocorreu de forma colaborativa entre o mim e ferramentas de Inteligência Artificial, utilizadas principalmente como suporte técnico durante as etapas de implementação, validação e aprimoramento do projeto.

Inicialmente conduzi as funcionalidades e a implementação das ideias iniciais, além de ser responsável por validar os resultados, realizar testes e buscar por aplicar refatorações no código sempre que necessário. 

Em paralelo, durante o desenvolvimento, a IA foi utilizada como ferramenta de consulta e auxílio para solucionar dúvidas, explorar possibilidades de implementação e corrigir problemas identificados. Nesse sentido, sua contribuição foi especialmente relevante na compreensão e implementação de chamadas assíncronas, no funcionamento e na identificação das saídas das integrações com serviços externos da Google e da Microsoft, no auxílio para a utilização de expressões regulares (Regex), na identificação e correção de bugs, na compreensão de conceitos específicos da linguagem JavaScript e na criação das conexões necessárias entre os diferentes arquivos do projeto.

Ademais, a IA contribuiu com sugestões de funcionalidades e melhorias que poderiam complementar a proposta inicial da aplicação, auxiliando na evolução da aplicação ao longo da sua construção.

Entretanto, para finalizar, a estilização visual da aplicação foi inteiramente desenvolvida com o auxílio da IA.
