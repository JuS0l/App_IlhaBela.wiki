- Text - Adiciona  um Texto. 
Parâmetro:
data: A string de texto a ser exibida.
style: Define o estilo do texto (fonte, tamanho, cor, etc.).
textAlign: Alinhamento do texto (left, right, center, etc.)


Container
O widget Container é um contêiner versátil que pode ser usado para adicionar padding, margens, bordas, cores de fundo e muito mais.

📦 Container:
child: O widget filho a ser contido.
padding: Define o espaço interno do contêiner.
margin: Define o espaço externo ao redor do contêiner.
decoration: Define a aparência do contêiner (cor, borda, sombra, etc.).
SearchBar
O widget SearchBar é utilizado para permitir que os usuários façam pesquisas. Ele geralmente inclui um campo de texto e um ícone de pesquisa.

🔍 SearchBar:
controller: Controlador do campo de texto.
hintText: Texto de dica a ser exibido no campo de pesquisa.
onChanged: Função a ser chamada quando o texto é alterado.
Map
O widget Map é utilizado para exibir mapas interativos, permitindo que os usuários visualizem e interajam com mapas geográficos.

🗺️ Map:
initialCameraPosition: Define a posição inicial da câmera no mapa.
markers: Define os marcadores a serem exibidos no mapa.
onMapCreated: Função a ser chamada quando o mapa é criado.
Calendar
O widget Calendar é utilizado para exibir um calendário interativo, permitindo que os usuários selecionem datas.

📅 Calendar:
initialDate: Data inicial selecionada.
firstDate: Primeira data disponível para seleção.
lastDate: Última data disponível para seleção.
onDateChanged: Função a ser chamada quando a data é alterada.
Essas são as descrições e parâmetros dos widgets conforme solicitado. Se precisar de mais alguma coisa, estou por aqui para ajudar!


- Image - Adiciona uma imagem.
Parâmetros: 
image: A fonte da imagem (ImageProvider).
width e height: Definem as dimensões da imagem.
fit: Como a imagem deve se ajustar ao seu contêiner (BoxFit).

- ElevatedButton - Adiciona um botão. Parâmetro: 
onPressed: Define a função a ser chamada quando o botão é pressionado.
child: O conteúdo do botão, geralmente um texto ou ícone.
style: Define o estilo do botão (cor, forma, elevação, etc.).

- DraggableScrollableSheet - Torna a tela rolável. 
Parâmetro:
builder: Constrói o conteúdo da folha rolável.
initialChildSize: Tamanho inicial da folha (0.0 a 1.0).
minChildSize: Tamanho mínimo da folha (0.0 a 1.0).
maxChildSize: Tamanho máximo da folha (0.0 a 1.0).

- IconButton - Adiciona ícones com funcionalidades de botões. 
Parâmetros: 
icon: O ícone a ser exibido.
onPressed: Define a função a ser chamada quando o botão é pressionado.
tooltip: Texto que aparece quando o botão é pressionado e mantido.

- Container - Um recipiente que pode ter outros widgets nele. Parâmetro:


- SearchBar - Adiciona uma barra de pesquisa. Parâmetro:
TextLabel

- Map - adiciona um mapa. Parâmetro:


- Calendar - Adiciona um calendário. Parâmetro:
