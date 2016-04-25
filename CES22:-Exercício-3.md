# Exercício 3: Encapsulamento

Dada uma classe time cujos principais atributos são os inteiros hour e minute, pede-se que sejam feitas as modificações necessárias de modo a oferecer a propriedade do encapsulamento.

## Implementação do Encapsulamento

Para efetuar o encapsulamento, os atributos hour e minute foram definidos como
`private int hour` e `private int minute`, de modo a restringir o acesso externo à classe a esses atributos.

Foram então adicionadas funções do tipo _public_ para que fosse possível definir os valores de _hour_ e _minute_ e também acessar tais valores.

Enquanto função definida como `public void setHour(int h)` serve para que o usuário possa definir um valor para _hour_, a função definida como `public int getHour()` serve para que o usuário receba o valor corrente de _hour_. O funcionamento das funções _setMinute()_ e _getMinute()_ é análogo para o atributo _minute_.

## Vantagens do Encapsulamento

A técnica de encapsulamento é responsável por restringir o acesso a atributos da classe a seus métodos internos, tornando-os desconhecidos para instâncias externas à classe, que poderão manipular então os atributos apenas indiretamente, através dos métodos disponíveis.

Como os métodos são os responsáveis por determinar como serão usados os atributos, o encapsulamento garante que o estado e comportamento do objeto sejam coesos.