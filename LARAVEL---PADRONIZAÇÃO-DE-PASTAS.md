
O laravel é um framework de back-end para aplicações web utilizado pela empresa para otimizar o tempo gasto na criação e organização de pastas de um site ou sistema, além de uma grande parte que envolve requisições ao banco de dados. Sempre que um projeto Laravel é criado, o framework cria as pastas abaixo listadas. Em cada uma delas é explicado qual tipo de arquivo e conteúdo deve ser guardado ou editado por todos os membros da empresa. É válido ressaltar que a empresa utiliza a arquitetura dispostas pelo Laravel de forma particular as suas convenções. além disso, é importante ressaltar que a arquitetura funciona com o padrão MVC (Model View Controller).
O intuito nesta parte do documento não é esclarecer as questões técnicas do framework de chamadas e métodos e entre outros. 

####  app

Nesta pasta é onde ficam as classes models do sistema. Dentro desta pasta, em Http>Controllers é onde ficarão as classes de controller do sistema.

#### bootstrap

A empresa não exige o uso desta pasta. O framework bootstrap é utilizado em outra pasta.

#### config

A empresa não exige o uso desta pasta.

#### database
A empresa não exige o uso desta pasta.

#### public

Esta é a pasta onde se encontram alguns materiais utilizados pelo desenvolvedor, cada um em suas respectivas pastas. As folhas de estilo (CSS) devem ficar na pasta “css”, as imagens devem ficar na pasta “images”, códigos com javascript devem ficar na pasta “js” e a folha de estilo do framework bootstrap deve estar dentro da pasta “>vendor>bootstrap”. Em “font-awesome>fonts” é onde se encontram as fontes das letras do sistema. 

#### resources

Dentro desta pasta, existirão ainda outras, porém, é recomendado somente  o uso da pasta View, é nela que ficará todo o html de uma página criada.

#### routes

Nesta pasta o arquivo que deve ser editado é o “web.php”. Este é o arquivo de rotas que deve ser usado em todo o site. Toda a lógica de redirecionamento deve estar codificado nesta pasta.

#### storage

A empresa não exige o uso desta pasta.

#### tests

A empresa não exige o uso desta pasta.
#### vendor

A empresa não exige o uso desta pasta
