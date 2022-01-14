## _Obtendo credências da API do Reddit_

Antes de começar certifique-se que que você tenha criado e logado no reddit.

- Digite a seguinte url no seu navegador depois que você estiver logado na sua conta: https://www.reddit.com/prefs/apps
- Crie um aplicativo associado a sua conta Reddit.
 ![passo 01](https://github.com/WilliamDutra/reddit-wrapper/wiki/images/passo_01.png)
- Preenchas as seguintes informações ( _nome, descriação  e redirecionar uri_ ), selecione a opção de **script** e depois clique em **criar aplicativo**
 ![passo 02](https://github.com/WilliamDutra/reddit-wrapper/wiki/images/passo_02.png)
- Depois de criado digite a seguinte url com as informações obtidas do seu aplicativo criado em sua conta Reddit
 ```https://www.reddit.com/api/v1/authorize?client_id=CLIENT_ID&response_type=code&state=QUALQUERSTING&redirect_uri=URL_CADASTRADA_NA_CRIACAO_DO_APP&duration=permanent&scope=* ```
![passo 03](https://github.com/WilliamDutra/reddit-wrapper/wiki/images/passo_03.png)
- Ao digitar a instrução acima você será redirecionado para a seguinte página
 ![passo 04](https://github.com/WilliamDutra/reddit-wrapper/wiki/images/passo_04.png)
- Basta clicar em permitir e pronto o seu aplicativo já estára pronto para uso.