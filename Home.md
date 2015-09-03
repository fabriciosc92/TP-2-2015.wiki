# Projeto de Xadrez

## Folha de estilo

**1 Folha de estilo java**<br>
**1.1 Organização dos arquivos**<br>
**1.1.1 No início da classe**<br>
Comentário com nome da classe e informações da classe.<br>
**1.1.2 Pacotes e importações**<br>
Após o comentário, pula-se uma linha e em seguida vem a descrição do pacote a qual a classe pertence, pula-se outra linha e adiciona-se as importações sem pular linhas entre elas.<br>
**1.1.3 Declaração de classes e interfaces**<br>
O nome das classes deverão vir no formato de camel case com a primeira letra maiúscula, e as interfaces também. Primeiro vem o qualificador de acesso da classe, nome da classe, primeiro as extensões de outras classes e depois pelas interfaces implementadas, seguindo o padrão da linguagem java.
Exemplo:

> /* Classe PecaRei<br>
>  *Representa a peça Rei do jogo de xadrez <br>
> */

> package model;

> import java.awt.Point;<br>
> import java.util.ArrayList;

> public class PecaRei extends Peca <br>
> {<br>
>     /* Atributos e métodos */<br>
> }

**1.2 Endentação**

Deverão ser evitadas linhas com mais de 80 caracteres. E para os casos de linhas que excedem este limite, deverão ser realizados quebras de linha após a virgula, após operadores, operadores lógicos. O alinhamento da nova linha deverá ser com o próximo nível. Cada endentação deverá conter 8 espaços alinhado com a margem direita. <br>A seguir serão mostrados exemplos corretos:<br>

> protected void adicionaPontoLista(int coluna,int linha,<br>
>         ArrayList<Point> listaPontosMovimento)<br>
> {<br>
>         /* Algum comando */<br>
> }<br>

variavelQualquer = algumMetodo(parametro1,
                                                             algumMetodo2(parametro2,
						parametro3));

if ( (condicao1  && condicao2)	|| (condicao3 && condicao4)(condicao5 && condicao6) )
{
//faça alguma coisa
}

A seguir serão exemplos de formas que não devem ser feitas a declaração de métodos e operações e condições. No if, os argumentos não seguem a indentação do início da expressão.
If ( (condicao1 || condicao2) && (condicao3 || condicao4))
{
	algumMetodo(parametro1,parametro2);
}
Neste exemplo, há dois erros, o primeiro que a primeira quebra de linha, a expressão seguinte se alinha com o início da declaração e na segunda, se alinha com o meio da expressão anterior.
int a = numero1 + numero2 +
numero3 + numero4 * (numero5 –
			numero6);

1.3 Declarações
1.3.1 Declarações por linha
	Deverá ser declarada uma variável por linha, seguida por comentário descrevendo-a. Em métodos, deverão ser realizadas declarações somente no começo dos blocos, evitando declarações que serão usadas fora dos blocos anônimos.

1.3.2 Inicialização
	Todas as variáveis que são declaradas deverão ser inicializadas a fim de evitar manipulação com dados incorretos.

Exemplo correto:

void meuMetodo()
{
	int i = 0;		 // variável1 qualquer
	int j = 0;	 	// variável2 qualquer
	if (condicao)
	{
		int var = 0;  	// variável apenas usada no bloco interno
	}
}

Devem ser evitados os exemplos abaixo:

Declarações de tipos diferentes em uma mesma linha, sem inicialização e comentário, que serão usadas no método apenas, ou declaradas dentro do bloco;

int variavel1, variavel2[];			
metodoMeu()
{
	if (condicao)
	{
		int variavelContadora= 0; 	//usada fora do bloco
	}
}
1.4 – Instruções

1.4.1 Instruções Simples

Cada linha deve conter no máximo um comunicado. Por exemplo:

argv ++; // Correto
argc--; // Correto  
argv ++; argc--; // EVITAR!

1.4.2 instruções compostas

Instruções compostas são declarações que contêm listas de instruções entre chaves "{} declarações". Consulte as seguintes seções por exemplos:

As demonstrações fechadas devem ser endentado mais um nível do que a instrução composta.

A chave de abertura deve estar na extremidade da linha que começa a instrução composta; a chave de fechamento deve começar uma linha e ser recuado para o início da instrução composta.

Os colchetes são usados em torno de todas as declarações, até mesmo declarações individuais, quando eles fazem parte de uma estrutura de controle, tais como um if-else ou for. Isto torna mais fácil para adicionar declarações sem introduzir acidentalmente erros devido a esquecer de adicionar chaves.

1.4.3 Instruções de return

Uma instrução com return não deve usar parênteses, a menos que faça retorno ao valor mais óbvio de alguma forma. Exemplo:

return;
return myDisk.size ();
return ( expressao ? size: DefaultSize);

1.4.4 if, if-else, if else-if else

As declarações de if-else devem ter a seguinte forma:

if (condição)
{
    instrução;
}

if (condição)
 {
    instrução;
}
else
{
    instrução;
}

if (condição)
{
    instrução;
}
 else if (condição)
{
    instrução;
}
 eles
{
    instrução;
}


Nota: declarações de if sempre é necessário usar chaves, {}. Evite o seguinte formulário passível de erro:
if (condição) // não utilizar este tipo, pois não utiliza as chaves {}!
     instrução;

1.4.5 instruções for
Uma instrução for deve ter a seguinte forma:
for (inicialização; condição; incremento)
{
    instrução;
}

Ao usar o operador “vírgula” na cláusula de inicialização ou atualização de uma instrução for, evitar a complexidade do uso de mais de três variáveis.

1.4.6 instruções while

A instrução while deve ter a seguinte forma:
while (condição)
{
    instrução;
}

1.4.7 instruções do-while
Uma instrução do-while  deve ter a seguinte forma:
do
{
    instrução;
}
while (condição);

1.4.8 As instruções de switch
Uma instrução de switch deve ter a seguinte forma:

switch (condição)
{
case ABC:
    instrução;
case DEF:
    instrução;
    break;
case XYZ:
    instrução;
    break;
default:
    instrução;
    break;
}

1.4.9 Instruções try-catch
Uma instrução de try-catch deve ter o seguinte formato:
try
{
    instrução;
}
catch (ExceptionClass e)
{
     instrução;							
}

Uma instrução de try-catch também pode ser seguido por finally, que executa com êxito independentemente se tem ou não um bloco try .
try
{
    instrução;
}
catch (ExceptionClass e)
{
     instrução;							
}
finally
{
    instrução;
}

1.5 Comentários
	A linguagem java permite três tipos de implementação de comentário, são eles: comentário em linha “ // “, comentário em bloco “ /* ... */ “ e o comentário de documentação “ /** ... */ ”. Os comentários serão utilizados para fornecer uma informação adicional ao código que não está contida nele, assim como serão dispensados comentários não relevantes para a interpretação do método ou classe ou funcionalidade criada.

1.5.1 Utilização dos comentários
1.5.1.1 Bloco de comentário
	Será utilizado para descrever os arquivos, métodos ou estrutura de dados  e algoritmos. Devem ser utilizados no começo de cada arquivo e depois dos métodos. Se utilizados dentro de métodos, estes devem estar de acordo com a indentação do código onde está inserido.
	Comentários pequenos inseridos em funções devem estar de acordo com a endentação e caso seja uma única linha de comentário, este deverá estar precedido de uma linha em branco.
if (condition)
{
    /* Explica alguma condição. */
     ...
}

1.5.1.2 Comentários de fim de linha
	Podem ser utilizados para realizar uma rápida explicação sobre alguma linha do código, entretanto não devem ser utilizados consecutivamente em várias linhas. Exceto para os casos em que for comentar várias linhas de código como no exemplo abaixo:

int altura = 0; 		// declara altura para cálculo de área de um triângulo

//if (condicao)
//{
//     minhaFuncao();	   
//}
//else
//{
//    return false;
//}


1.5.1.3 Comentário de documentação
	Deve ser utilizado para documentar classes métodos, interfaces, atributos. Deve conter apenas um comentário de documentação por classe, interface. Após a primeira linha do comentário, as linhas seguintes deverão conter um asterisco seguidos de um espaço para identação.
/**
 * Um exemplo para documentação...
 * Classe Peao
 */