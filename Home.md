#  Avaliação Final para as Disciplinas de Desenvolvimento Colaborativo e Multiplataforma;

## Exercício 1 (5 pontos) - Crie uma classe para realizar o cálculo de Bhaskara. A fórmula de Bhaskara é um cálculo matemático para determinar as raízes de uma função de segundo grau por meio de seus coeficientes. Esse coeficiente que multiplica a variável desconhecida (x) das equações.  
A termologia da fórmula é uma homenagem ao seu criador, o professor e astrólogo indiano Bhaskara Akaria. Ele é tido como um dos principais matemáticos do século XII. 

![](https://images.educamaisbrasil.com.br/content/banco_de_imagens/guia-de-estudo/D/formula-bhaskara-matematica.jpg) 

A figura dentro da raiz na fórmula de Bhaskara é nomeada de discriminante. Seu símbolo é a letra grega delta e apresenta a determinada fórmula:

![](https://images.educamaisbrasil.com.br/content/banco_de_imagens/guia-de-estudo/D/formula-discriminante-bhaskara-matematica.jpg)

• Se o delta for maior que zero, a equação terá dois valores reais e distintos; (Raiz)

• Se o delta for igual a zero, a equação terá somente um valor real ou dois resultados iguais; 

• Se o delta for menor que zero, a equação não possuirá valores reais. 

Dentro da classe que você criará, implemente uma função para realizar o cálculo do delta de Bhaskara, perceba que o delta pode ter três tipos de resultados diferentes, você precisa tratar cada resultado:

•	Para situações do delta maior que zero, retorne o maior valor das raízes;

•	Para situações do delta igual a zero, retorne o valor zero;

•	Para situações do delta menor que zero, retorne o valor -1.

### -Em cima do que é proposto, foi criado a Classe fazendo a formula de Baskara e foi criada os seguintes conjuntos IF e Else dentro da classe:

        public double Bhaskara1(double a1, double b1, double c1)
        {
            double delta = (b1 * b1) - (4 * a1 * c1);
            double partA = a1 * 2;
            double partB = b1 * -1;
            double partC = partB + delta;
            double partC2 = partB - delta;
            double x1 = (partC / partA); 
            double x2 = (partC2 / partA);

            if (delta > 0)
            {
                if (x1 >= x2)
                {
                    return x1;
                }
                else
                {
                    return x2;
                }
            }
            else if( delta == 0)
            {
                return 0;
            }
            else
            {
                return -1;
            }
        }

### Em cima disso foi criado uma Projeto de Teste de Unidade, para validar os cálculos obtidos:


        public void TestBaskara(double a, double b, double c, double resultadoteste)
        {
            //Arrange
            double resultado;
            Baskara BaskaraTest = new Baskara();

            //Action
            resultado = BaskaraTest.Bhaskara1(a, b, c);

            //Assert
            Assert.AreEqual(resultado, resultadoteste);
        }

##Exercício 2 (5 pontos)- Crie uma classe Pessoa que possua como atributos apenas o nome e a idade da pessoa. Nesta classe você implementará uma função que verificará se a idade da pessoa é um número primo ou não, atenção: a função retornará uma string como resultado e terá um objeto do tipo pessoa como parâmetro de passagem. Existem infinitas funções simples na internet que ensinam a realizar o cálculo de verificação de números primos. 
Após a criação da classe de cálculo, implemente um projeto de teste para verificar se o seu cálculo está correto. Utilize o framework Moq. Utilize um decorator na sua função de teste para pelo menos 4 casos

###Foi criado a Classe Pessoa onde contem o calculo de resto que consegue definir se o numero é ou não primo, conforme segue o código:

        public string VerificaIdade(Pessoa p)
        {
            

            Resultado = p.Idade.ToString();
            try
            {
                for (int i = 2; i < p.Idade; i++)
                {
                    int resto = p.Idade % i;
                    if (resto == 0)
                    {
                        p.Resultado = p.Idade + " não é um número primo";
                        i = p.Idade;
                    }
                    else
                    {
                        p.Resultado = p.Idade + " é um número primo";
                    }
                }
            }
            catch (Exception e)
            {
                Console.WriteLine("Erro ao Verificar nº primo");
                Console.WriteLine(e);
            }
            return p.Resultado;
        }

###Após isso Foi Criado um Projeto de Teste Xunit com Moq para poder validar essa classe e ver se o resultado chegaria ao desejado, conforme segue um dos exemplos do código:

        [Fact]
        public void VerificaIdadeTest1()
        {
            //Arrange
            Pessoa Miguel = new Pessoa();
            Miguel.Idade = 17;

            Mock<IVerificaIdade> mock = new Mock<IVerificaIdade>();
            mock.Setup(m => m.VerificaIdade(Miguel)).Returns(17 + " é um número primo");

            Pessoa verifica = new Pessoa();

            //Action
            var resultadoEsperado = mock.Object.VerificaIdade(Miguel);
            var resultado = verifica.VerificaIdade(Miguel);

            //Assert
            Assert.Equal(resultado, resultadoEsperado);
        }

-Após a confirmação de todos os Teste foi realizado o Commit de toda a Solução neste repositório no Github.