## **Estrutura do projeto**

Quando se fala em “estrutura do projeto”, quero dizer como organizar seus arquivos, suas pastas, sub-pastas, sub-arquivos, enfim, como seu projeto deverá se organizar daqui pra frente. Segue exemplo:

### Pastas

![Folder](https://i.imgur.com/mbV52nU.png)

Sempre vamos iniciar, dentro da pasta **lib**, com a pasta **src**, dentro dela, seguimos com a criação de nossos componentes, criando a pasta **components**, dentro teremos, por exemplo, a **login component** e dentro de cada **"algum componente"**, teremos sua pasta de **Utils** com o arquivo: **nome_do_componente_pricipal_utils.dart** assim como nosso arquivo para gerenciar nossos requests de API.

No nosso arquivo de Utils, vamos separar nossos componentes/widgets do componente principal. Segue exemplo:

### Componentes

![Componente](https://i.imgur.com/tV23Fjw.png "Componente")

Com isso, mantemos nosso código limpo e conciso, e no componente **Utils** referente ao principal, estarão nossos widgets desenvolvidos.

No nosso arquivo de **network**, é onde ficarão todas as conexões necessárias daquele componente, por exemplo, no **network_login.dart** teremos apenas a requisição para fazer o login, e assim por diante com os demais componentes do projeto.