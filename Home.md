# Projeto de Xadrez

## Folhas de estilo

### 1 Folha de estilo java
**1.1 Organização dos arquivos**

**1.1.1 No início da classe**

Comentário com nome da classe e informações da classe.

**1.1.2 Pacotes e importações**

Após o comentário, pula-se uma linha e em seguida vem a descrição do pacote a qual a classe pertence, pula-se outra linha e adiciona-se as importações sem pular linhas entre elas.

**1.1.3 Ordem de organização das declarações**

A organização das declarações dentro de uma classe qualquer deve ser:
* Bloco de comentário com informações da classe
* Pacote
* Importações
* Declaração da classe
* Atributos:
    * Constantes
    * Públicos
    * Package
    * Protected
    * Private
* Métodos:
  * Publicos
  * Package
  * Protected
  * Private

**1.1.4 Declaração de classes e interfaces**<br>
O nome das classes deverão vir no formato de camel case com a primeira letra maiúscula, e as interfaces também. Primeiro vem o qualificador de acesso da classe, nome da classe, primeiro as extensões de outras classes e depois pelas interfaces implementadas, seguindo o padrão da linguagem java.
Exemplo:

    /* Classe PecaRei
    *Representa a peça Rei do jogo de xadrez
    */

    package model;

    import java.awt.Point;
    import java.util.ArrayList;

    public class PecaRei extends Peca
    {
        /* Atributos e métodos */
    }

**1.2 Endentação**

Deverão ser evitadas linhas com mais de 80 caracteres. E para os casos de linhas que excedem este limite, deverão ser realizados quebras de linha após a virgula, após operadores e operadores lógicos. O alinhamento da nova linha deverá ser com o próximo nível. Cada endentação deverá conter 4 espaços alinhado com a margem esquerda do nível anterior. <br>A seguir serão mostrados exemplos corretos:<br>

    protected void adicionaPontoLista( int coluna,int linha,
        ArrayList<Point> listaPontosMovimento )
    {
        /* Algum comando */
    }

Outro exemplo <br>

    pecaTorreTestada = new PecaTorre( parametro1, parametro2,
        parametro3 );

Exemplo com condicional <br>

    if ( (condicao1  && condicao2) || (condicao3 && condicao4) ||
        (condicao5 && condicao6) )
    {
        /* faça alguma coisa */
    }

A seguir serão **exemplos de formas que não devem ser feitas** a utilização da endentação com  operações e condições. No if, os argumentos não seguem a endentação, nem a regra de quebrar linha após o operador.<br>

    if ( (condicao1 || condicao2) && (condicao3 
    || condicao4) )
    {
            algumMetodo(parametro1,parametro2);
    }

Neste exemplo, há dois erros de endentação, o primeiro que é a quebra de linha antes do operador, a expressão seguinte se alinha com o início da declaração.

    int a = numero1 + numero2 
    + numero3 + numero4 * (numero5 –
                    numero6);

**1.3 Declarações**
**1.3.1 Declarações por linha**
Deverá ser declarada uma variável por linha, seguida por comentário descrevendo-a. Em métodos, deverão ser realizadas declarações somente quando for utilizar a variável dentro dos blocos, evitando declarações que serão usadas fora dos blocos.

**1.3.2 Inicialização**
	Todas as variáveis que são declaradas deverão ser inicializadas a fim de evitar manipulação com dados incorretos.<br>

Exemplo correto:

    static ArrayList<Point> pontosMovimentosRei()
    {
        int posicaoColuna = 0; 			//Coluna inicial onde estará a peça no tabuleiro
        posicaoColuna =  COLUNA;
        int posicaoLinha = 0;			//Linha inicial onde estará a peça no tabuleiro
        posicaoLinha = LINHA;
        Point ponto = null;                         //Ponto inicial da peça
        ponto = new Point( posicaoColuna, posicaoLinha );
        /* Continuação do código */
    }

Devem ser evitados os exemplos abaixo:

Declarações de tipos diferentes em uma mesma linha, sem inicialização e comentário, que serão usadas no método apenas, ou declaradas dentro do bloco.

    int variavel1, variavel2[];         //Impossível comentar cada variável


    int metodoMeu()
    {
        if (condicao)
        {
            int variavelContadora= 0; 	//usada fora do bloco
        }
        return variavelContadora;
    }

**1.4 – Instruções**

**1.4.1 Instruções Simples**

Cada linha deve conter no máximo um comunicado. Por exemplo:

    argv ++; //Correto!
    argc--; //Correto!
    argv ++; argc--; //Evitar!

**1.4.2 instruções compostas**

Instruções compostas são declarações que contêm listas de instruções entre chaves "{} declarações". <br>

A chave de abertura deve estar na linha abaixo da que começa a instrução composta, alinhada com o começo da expressão. A chave de fechamento deve estar alinhada com a chave de abertura.<br>

Os colchetes são usados em torno de todas as declarações, até mesmo declarações individuais, quando eles fazem parte de uma estrutura de controle, tais como um if-else ou for. Isto torna mais fácil para adicionar declarações sem introduzir acidentalmente erros devido a esquecer de adicionar chaves.

**1.4.3 Instruções de return**

Uma instrução com return não deve usar parênteses, a menos que faça retorno ao valor mais óbvio de alguma forma. Exemplo:

    return;
    return myDisk.size();
    return ( expressao ? size : DefaultSize );

**1.4.4 if, if-else, if else-if else**

As declarações de if-else if-else devem ter a seguinte forma:

    if(coluna == linha)
    {
        super.adicionaPontoLista(coluna, linha, listaPontosMovimento);
    }
    else if( (coluna + linha) == 
        (super.getPosicaoPecaColuna() + super.getPosicaoPecaLinha()))
    {
        super.adicionaPontoLista(coluna, linha, listaPontosMovimento);
    }
    else if( (coluna == super.getPosicaoPecaColuna()) ||
        linha == super.getPosicaoPecaLinha())
    {
        super.adicionaPontoLista(coluna, linha, listaPontosMovimento);
    }

> Nota: declarações de if sempre é necessário usar chaves, {}. Evite o seguinte formulário passível de erro:<br>
> if ( (coluna + linha) == 0 )     // não utilizar este tipo, pois não utiliza as chaves {}!<br>
>      coluna++;

**1.4.5 instruções for**

Uma instrução for deve ter a seguinte forma:

    for( int coluna = 0; colunas < 8; coluna++ )
    {
        linha++;
    }

> Nota: Ao usar o operador “vírgula” na cláusula de inicialização ou atualização de uma instrução for, evitar a complexidade do uso de mais de três variáveis.

**1.4.6 instruções while**

A instrução while deve ter a seguinte forma:

    while ( condição )
    {
        instrução;
    }

**1.4.7 instruções do-while**

Uma instrução do-while  deve ter a seguinte forma:

    do
    {
        instrução;
    } while( condição );

**1.4.8 As instruções de switch**

Uma instrução de switch deve ter a seguinte forma:

    switch( condição )
    {
    case ABC:
        instrução;
        break;
    case DEF:
        instrução;
        break;
    default:
        instrução;
     }

**1.4.9 Instruções try-catch**

Uma instrução de try-catch deve ter o seguinte formato, podendo ou não ter o bloco finally, que executa com êxito independentemente se tem ou não um bloco try.

    try
    {
        instrução;
    } 
    catch( ExceptionClass e )
    {
        instrução;							
    }
    finally
    {
        instrução;
    }

**1.5 Comentários**

A linguagem java permite três tipos de implementação de comentário, são eles: comentário em linha “ // “, comentário em bloco “ /* ... */ “ e o comentário de documentação “ /** ... */ ”. Os comentários serão utilizados para fornecer uma informação adicional ao código que não está contida nele, assim como serão dispensados comentários não relevantes para a interpretação do método ou classe ou funcionalidade criada.

**1.5.1 Utilização dos comentários**

**1.5.1.1 Bloco de comentário**

Será utilizado para descrever os arquivos, métodos ou estrutura de dados  e algoritmos. Devem ser utilizados no começo de cada arquivo e antes dos métodos. Se utilizados dentro de métodos, estes devem estar de acordo com a endentação do código onde está inserido.<br>
Comentários pequenos inseridos em funções devem estar de acordo com a endentação e caso seja uma única linha de comentário, este deverá estar precedido de uma linha em branco.

    if ( linha == coluna && linha == getPosicaoLinha() )
    {
        /* A cordenada da linha e coluna é a mesma que a da peça. Andar uma linha! */
        linha++;
    }

**1.5.1.2 Comentários de fim de linha**

Podem ser utilizados para realizar uma rápida explicação sobre alguma linha do código, entretanto não devem ser utilizados consecutivamente em várias linhas. Exceto para os casos em que for comentar várias linhas de código como no exemplo abaixo:

    int linhaPosicao = 0; 		//declara a linha de posição de uma peça

    //if (condicao)
    //{
    //     minhaFuncao();	   
    //}
    //else
    //{
    //    return false;
    //}

**1.5.1.3 Comentário de documentação**

Deve ser utilizado para documentar classes métodos, interfaces, atributos. Deve conter apenas um comentário de documentação por classe, interface. Após a primeira linha do comentário, as linhas seguintes deverão conter um asterisco seguidos de um espaço para endentação.

    /**
     * Um exemplo para documentação...
     * Classe Peao
     */

### 2 Folha de estilo CSS

**2.1 IDs e Classes**

IDs e classes deve conter letras minúsculas e palavras devem ser separadas por um hífen. por exemplo:

    <td class="alt-row"></td>

**2.2 Estilo Bloco**

Cada bloco de estilo devem aderir ao seguinte formato:

    selector { property: value; }
    selector-2 {
        property: value;
        property: value;
    }

Cada selector deve:
* ser, por si própria linha
* ser seguido por um espaço
* acabar em uma chave de abertura na mesma linha
* ser fechado com uma cinta em uma nova linha sem recuo
Cada par propriedade-valor deve:
* estar em sua própria linha
* ser recuado com dois espaços
* conter um espaço após o cólon

**2.3 Cabeça de Documento**

    /*************************************************
        Rain CSS Coding Standards outlined at http://standards.mediarain.com/html-css
        Color Reference:
        red: #FF0000
        blue: #0000FF
        gray: #333333
    *************************************************/

Cada folha de estilos principal deve conter um cabeçalho do documento. A cabeça deve incluir uma referência a este documento padrões de codificação (http://standards.mediarain.com/html-css). Essa referência irá ajudar desenvolvedores quaisquer novas ou fora estar ciente das diretrizes de codificação que deve seguir.
Opcionalmente, o cabeçalho do documento pode conter uma referência de cor. A referência de cor é um índice de cores utilizada no projeto. Esta referência torna mais fácil identificar valores de cor específicos sem um seletor de cores. Também é útil quando uma cor é atualizado, uma vez que uma localização rápida / substituição pode ser concluída.
Uma descrição, tabela de conteúdo, ou outros metadados podem ser incluídos nesta cabeça, conforme apropriado.

**2.4 Seções**

Blocos de estilo CSS devem ser agrupados por seção e ordenados de acordo com a marcação no documento HTML. Seções comuns incluem o seguinte:

* Global
* Tipo
* Formulários
* Cabeçalho
* Navegação
* Conteúdo
* Rodapé

Pode ser adicionado seções PAGE- ou específica do layout. Seções devem ser indicadas com comentários que utilizam o seguinte formato:

    /*************************************
    *
    * @Section: Global
    *
    **************************************/

Duas linhas vazias devem preceder cada seção de comentários. O símbolo "@" é usado para atravessar rapidamente a folha de estilo usando o recurso de um editor de texto "Localizar próxima".

### 3.0 Folha de estilo Java Script

**3.1 Variáveis**

Adotamos todas as letras em minúsculo, porém as palavras são separadas por um underscore.

    var minha_variavel_numero = 1;

**3.2 Espaços ao redor de Operadores**

Sempre colocar espaços ao redor de operadores (= + / * ), e depos de vígulas:

    var x = y + z;
    var values = ["Volvo", "Saab", "Fiat"];

**3.3 Endentação do Código**

Sempre usar 4 espaços para endentaçao

    function toCelsius(fahrenheit) {
        return (5/9) * (fahrenheit-32);
    }

**3.4 Regras de Declaração**

* Sempre finalizar uma declaração simples com ponto e vírgula.

    var values = ["Volvo", "Saab", "Fiat"];
    var person = {
        firstName: "John",
        lastName: "Doe",
        age: 50,
        eyeColor: "blue"
    };

* Abrir chave no final da primeira linha
* Dar um espaço antes da abertura de chave
* Fechar a chave em uma nova linha, sem espaços
* Não finalizar a declaração composta com ponto e vírgula

    function toCelsius(fahrenheit) {
        return (5/9) * (fahrenheit-32);
    }
    for (i = 0; i < 5; i++) {
        x += i;
    }
    if (time < 20) {
        greeting = "Good day";
    } else {
        greeting = "Good evening";
    }

**3.5 Objetos**

Regras Gerais para definir objetos:
* Colocar a abertura de chave na mesma linha do nome do objeto
* Colocar dois pontos mais um espaço entre cada propriedade e o
seu respectivo valor
* Usar aspas ao redor de valores String, e não usar ao redor de
valores numéricos
* Não adicionar vírgula depois do valor da última propriedade
* Sempre terminar a definição de um objeto com ponto e vírgula

    var person = {
        firstName: "John",
        lastName: "Doe",
        age: 50,
        eyeColor: "blue"
    };

* Pequenos objetos podem ser escritos de maneira comprimida em apenas uma linha

    var person = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};

**3.6 Tamanho da linha**

Para facilitar a leitura, evite linhas com mais de 80 caracteres.
Se uma declaração em JavaScript não couber em uma linha, o melhor lugar para quebrar a
linha será após um operador ou uma vírgula.

    document.getElementById("demo").innerHTML =
    "Hello Dolly.";

**3.7 Convenção de nomeclaturas**

Sempre use a mesma convenção de nomeclaturas em todo código:
* Nomes de variáveis e funções escritas em camelCase
* Variáveis Globais escritas em MAIÚSCULO
* Constantes escritas em MAIÚSCULO

