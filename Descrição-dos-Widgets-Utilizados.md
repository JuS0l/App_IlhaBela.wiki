- **Text** - Adiciona  um Texto. 

**Parâmetros**:

**data**: A string de texto a ser exibida.

**style**: Define o estilo do texto (fonte, tamanho, cor, etc.).

**textAlign**: Alinhamento do texto (left, right, center, etc.)


***


- **Image** - Adiciona uma imagem.

**Parâmetros**: 

**image**: A fonte da imagem (ImageProvider).

**width e height**: Definem as dimensões da imagem.

**fit**: Como a imagem deve se ajustar ao seu contêiner (BoxFit).

***

- **ElevatedButton** - Adiciona um botão. 

**Parâmetros**: 

**onPressed**: Define a função a ser chamada quando o botão é pressionado.

**child**: O conteúdo do botão, geralmente um texto ou ícone.

**style**: Define o estilo do botão (cor, forma, elevação, etc.).


***

- DraggableScrollableSheet - Torna a tela rolável. 

**Parâmetros**:

**builder**: Constrói o conteúdo da folha rolável.

**initialChildSize**: Tamanho inicial da folha (0.0 a 1.0).

**minChildSize**: Tamanho mínimo da folha (0.0 a 1.0).

**maxChildSize**: Tamanho máximo da folha (0.0 a 1.0).

***

- **IconButton** - Adiciona ícones com funcionalidades de botões. 

**Parâmetros**: 

**icon**: O ícone a ser exibido.

**onPressed**: Define a função a ser chamada quando o botão é pressionado.

**tooltip**: Texto que aparece quando o botão é pressionado e mantido.

***

- **Container** - Um recipiente que pode ter outros widgets nele. 

**Parâmetros**:

**child**: O widget filho a ser contido.

**padding**: Define o espaço interno do contêiner.

**margin**: Define o espaço externo ao redor do contêiner.

**decoration**: Define a aparência do contêiner (cor, borda, sombra, etc.).

***

- **SearchBar** - Adiciona uma barra de pesquisa. 

**Parâmetros**:

**controller**: Controlador do campo de texto.

**hintText**: Texto de dica a ser exibido no campo de pesquisa.

**onChanged**: Função a ser chamada quando o texto é alterado.

***

- **Map** - adiciona um mapa. 

**Parâmetros**:

**initialCameraPosition**: Define a posição inicial da câmera no mapa.

**markers**: Define os marcadores a serem exibidos no mapa.

**onMapCreated**: Função a ser chamada quando o mapa é criado.

***

- **Calendar** - Adiciona um calendário. 

**Parâmetros**:

**initialDate**: Data inicial selecionada.

**firstDate: Primeira data disponível para seleção.

**lastDate**: Última data disponível para seleção.

**onDateChanged**: Função a ser chamada quando a data é alterada.