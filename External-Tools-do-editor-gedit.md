# Executando scripts do Shell dentro do gedit

>A ferramenta external tools do editor de texto gedit permite executar scripts do Shell a partir de 
>atalhos do teclado e direcionar a saída para o próprio arquivo de texto que está aberto no gedit.

[Exemplos de uso](https://github.com/Dirack/Estudos/tree/master/Manage_External_Tools)

Para tanto, abra o menu 'Text Editor' do gedit e acesse 'Manage External Tools', como na imagem abaixo:

![Manage external tools do gedit](https://github.com/Dirack/Images/blob/master/Screenshot%20from%202019-02-17%2014-40-46.png)

A janela do 'Manage External Tools' abrirá em seguida. Você poderá adicionar seus próprios scripts do Shell
clicando no botão '+' no canto inferior esquerdo da tela 'Manage External Tools'. Salve um atalho de teclado em 
'Shortcut Key' para ativar a execução do seu script (Deve ser um atalho que ainda não é usado). 
E escolha 'insert at cursor position' para direcionar a saída do seu script
à posição atual do cursor no arquivo de texto que estiver aberto no gedit.
Exemplo, na imagem abaixo tem um script que adiciona a saída "\<button\>Botão\</button\>"
 ao meu arquivo de texto, quando pressiono 
'Ctrl+Alt+B':

![Editando manage external tools do gedit](https://github.com/Dirack/Images/blob/master/Screenshot%20from%202019-02-17%2014-41-05.png)

Exemplo da saída do script da imagem acima quando o atalho 'Crtl+Alt+B' é pressionado:

![Saída do script em manage external tools do gedit](https://github.com/Dirack/Images/blob/master/Screenshot%20from%202019-02-17%2015-01-40.png)

Você também poderá manipular algumas variáveis de ambiente do gedit para obter informações sobre o
documento atual, exemplo:

* GEDIT_CURRENT_DOCUMENT_LANGUAGE (Linguagem do documento, se é Shell Script, HTML, etc. Se for um
arquivo de texto comum, esta variável será vazia).

* GEDIT_CURRENT_LINE_NUMBER (Linha atual onde o cursor está posicionado)

* GEDIT_CURRENT_DOCUMENT_NAME (Nome do arquivo atual)

* GEDIT_CURRENT_DOCUMENT_PATH (Endereço do arquivo atual)

Mais informações e a lista completa das variáveis de ambiente acima
podem ser encontradas no seguinte link (Material em Inglês):

[External Tools do gedit](https://wiki.gnome.org/Apps/Gedit/Plugins/ExternalTools)
