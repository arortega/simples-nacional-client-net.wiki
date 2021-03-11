# Integração com o portal da prefeitura

Índice

* [Introdução](https://github.com/arortega/simples-nacional-client-net/wiki/Integra%C3%A7%C3%A3o-com-o-portal-da-prefeitura#introdu%C3%A7%C3%A3o)

* [Requisitos](https://github.com/arortega/simples-nacional-client-net/wiki/Integra%C3%A7%C3%A3o-com-o-portal-da-prefeitura#requisitos)

* [Segurança](https://github.com/arortega/simples-nacional-client-net/wiki/Integra%C3%A7%C3%A3o-com-o-portal-da-prefeitura#seguran%C3%A7a)

* [Setup da aplicação](https://github.com/arortega/simples-nacional-client-net/wiki/Integra%C3%A7%C3%A3o-com-o-portal-da-prefeitura#setup-da-aplica%C3%A7%C3%A3o)

  - [Controller](https://github.com/arortega/simples-nacional-client-net/wiki/Integra%C3%A7%C3%A3o-com-o-portal-da-prefeitura#controller)

    - [Entendendo o código](https://github.com/arortega/simples-nacional-client-net/wiki/Integra%C3%A7%C3%A3o-com-o-portal-da-prefeitura#entendendo-o-c%C3%B3digo)

  - [Rotas](https://github.com/arortega/simples-nacional-client-net/wiki/Integra%C3%A7%C3%A3o-com-o-portal-da-prefeitura#rotas)

    - [Entendendo o código](https://github.com/arortega/simples-nacional-client-net/wiki/Integra%C3%A7%C3%A3o-com-o-portal-da-prefeitura#entendendo-o-c%C3%B3digo-1)

  - [View](https://github.com/arortega/simples-nacional-client-net/wiki/Integra%C3%A7%C3%A3o-com-o-portal-da-prefeitura#view)

    - [Entendendo o código](https://github.com/arortega/simples-nacional-client-net/wiki/Integra%C3%A7%C3%A3o-com-o-portal-da-prefeitura#entendendo-o-c%C3%B3digo-2)

# Introdução

O GSN (Gestão do Simples Nacional) foi projetado para ser incorporado aos portais das prefeituras, potencializando, assim, a experiência dos usuários - auditores fiscais e contribuintes - que não precisarão acessar outro portal para ter acesso às informações disponíveis.

# Requisitos

Como a aplicação GSN é, basicamente, código html/javascript/css, basta que a prefeitura possua um portal web e que disponibilize uma view que encapsulará o GSN para ser apresentado aos usuários.

# Segurança

Integrações entre sistemas vem se tornando cada vez mais comum e a garantia da segurança dos dados se tornou o principal desafio.
Para isso a indústria criou o framework OAuth [RFC 6749](https://tools.ietf.org/html/rfc6749) que na sua versão 2 automatiza e facilita a gestão segura da integração entre sistemas.

Após o processo de autenticação/autorização é criado um token que é transmitido ao client via JWT (Json Web Token). JWT é um padrão aberto e seguro para transmitir e armazenar objetos JSON entre diferentes sistemas (clientes) e foi definido na [RFC 7519](https://tools.ietf.org/html/rfc7519).

Ao autenticar o token, o servidor, usando seu certificado digital, estabelece um canal seguro (SSL) de comunicação com o cliente via https.

# Setup da aplicação

Para que o GSN seja executado pelo portal da prefeitura é necessária a criação de uma view. Essa view deverá carregar alguns scripts CSS, definir algumas variáveis de ambiente que configuram o GSN e, também, carregar um javascript que executará a aplicação GSN.

Para auxiliar a integração foi criado um programa ASP.Net MVC para servir de exemplo sobre como usar a integração com OAuth 2 e demonstrar como acessar o client GSN que facilita a obtenção do token de acesso. Este token contém todas as informações de acesso do usuário para que os sistemas envolvidos possam compartilhar a gestão de acesso.
O client GSN está disponível via nugget package e deve ser adicionado ao projeto:

```bash
dotnet add package ACL.SimplesNacional.Client --version 0.9.1
``` 

## Controller

No exemplo criamos um controller chamado SimplesNacionalController, que é o responsável por garantir o acesso seguro das informações,  definir alguns parâmetros que serão passados para a aplicação do GSN e, ao final da parametrização, vai abrir a view da aplicação.

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using ACL.SimplesNacional.Client;
using Microsoft.AspNetCore.Mvc;

namespace DemoGSN.Web.Controllers
{
    public class SimplesNacionalController : Controller
    {
        public async Task<IActionResult> Index()
        {
            var claims = new Dictionary<string, string>
            {
                { "role" , "sn-contrib" },
                { "name" , "Usuário Demonstração" },
                { "matricula" , "123456"},
            };

            var token = await new SimplesNacionalClient("https://auth.aclti.com.br/", "demo_client", "demoC@123#!").ObterUserToken("11111111111", "senha", claims);

            ViewData.Add("accessToken", token.Access);
            ViewData.Add("claims", token.Claims);
            ViewData.Add("Versao", System.Reflection.Assembly.GetExecutingAssembly().GetName().Version.ToString());

            ViewData.Add("ApiAnalise", "https://simplesnacional-treinamento.aclti.com.br/api/fiscalizacao");
            ViewData.Add("ApiFiscalizacao", "https://simplesnacional-treinamento.aclti.com.br/api/fiscalizacao");
            ViewData.Add("ApiDTE", "https://simplesnacional-treinamento.aclti.com.br/api/dte");
            ViewData.Add("ApiImportacaoGerencial", "https://simplesnacional-treinamento.aclti.com.br/api/importacaoGerencial");

            return View();
        }
    }
}
```
### Entendendo o código

Como mencionado acima, utilizamos OAuth 2 para autenticar e autorizar aplicações a utilizar o GSN. Isso cria uma relação de confiança entre as aplicações.

A gestão de acesso dos usuários fica a cargo do portal da prefeitura, porém o GSN necessita saber algumas informações do usuário para que possa habilitar/desabilitar alguns recursos.

Basicamente o GSN precisa saber o perfil do usuário (contribuinte, fiscal, consulta, etc), seu nome e sua matricula e essas informações são definidas no sistema como **claims**.

```csharp
            var claims = new Dictionary<string, string>
            {
                { "role" , "sn-contrib" },
                { "name" , "Usuário Demonstração" },
                { "matricula" , "123456"},
            };
```

Para obter o **token** de acesso é necessário informar ao client a URL de autenticação, o id do client (identifica o sistema que está se integrando ao GSN) e sua senha. Após isso informamos ao client os dados do usuário que está acessando o sistema. Esses dados são compostos pelo CPF, uma senha padrão e as claims criadas anteriormente.

```csharp
            var token = await new SimplesNacionalClient("https://auth.aclti.com.br/", "demo_client", "demoC@123#!").ObterUserToken("11111111111", "senha", claims);
```

De posse do token podemos criar os parâmetros accessToken e claims que serão utilizados pela view.

```csharp
            ViewData.Add("accessToken", token.Access);
            ViewData.Add("claims", token.Claims);
```

Precisamos, também, definir os parâmetros de:
* **versao**: Utilizado para auxiliar a atualização dos scripts de css/javascript;
* **ApiAnalise**: URL da api de análise do GSN
* **ApiFiscalizacao**: URL da api de fiscalização do GSN
* **ApiDTE**: URL da api do DTE
* **ApiImportacaoGerencial**: URL da api de importação gerencial

```csharp
            ViewData.Add("Versao", System.Reflection.Assembly.GetExecutingAssembly().GetName().Version.ToString());

            ViewData.Add("ApiAnalise", "https://simplesnacional-treinamento.aclti.com.br/api/fiscalizacao");
            ViewData.Add("ApiFiscalizacao", "https://simplesnacional-treinamento.aclti.com.br/api/fiscalizacao");
            ViewData.Add("ApiDTE", "https://simplesnacional-treinamento.aclti.com.br/api/dte");
            ViewData.Add("ApiImportacaoGerencial", "https://simplesnacional-treinamento.aclti.com.br/api/importacaoGerencial");
```
## Rotas
O GSN utiliza roteamento interno para acessar suas páginas, mas para isso é necessário que o portal da prefeitura repasse as requisições que lhe dizem respeito. Isso é feito através da criação de uma rota customizada conforme exemplo:

```csharp
            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllerRoute(
                    name: "default",
                    pattern: "{controller=Home}/{action=Index}/{id?}");
                endpoints.MapControllerRoute(name: "simplesnacional",
                    pattern: "SimplesNacional/{*Index}",
                    defaults: new { controller = "SimplesNacional", action = "Index" });
            });
```

### Entendendo o código

No ASP.Net MVC definimos que toda requisição que entre em https://seuportal.org.br/simplesnacional seja direcionada para o controller **SimplesNacional** na action **Index**. Isso possibilita trabalhar com as rotas do GSN dentro do portal da prefeitura e, a cada requisição, o sistema passa novamente os parâmetros/token para o GSN.

```csharp
                endpoints.MapControllerRoute(name: "simplesnacional",
                    pattern: "SimplesNacional/{*Index}",
                    defaults: new { controller = "SimplesNacional", action = "Index" });
```

## View

A view deve carregar o css do bootstrap, das fontes e do estilo da aplicação. Deve, também, criar variáveis globais acessíveis via javascript com os parâmetros criados no controller e ao final carregar o javascript da aplicação.

```html
@section head {
    <link href="https://simplesnacional.aclti.com.br/static/css/bundle.fonts.css?versao=@(ViewData["Versao"])" rel="stylesheet" />
    <link href="https://simplesnacional.aclti.com.br/static/css/bundle.styles.css?versao=@(ViewData["Versao"])" rel="stylesheet" />
}
@section scripts {
    <script>
        sessionStorage.setItem('authToken', '@Html.Raw(ViewData["accessToken"])');
        sessionStorage.setItem('authClaims', '@Html.Raw(ViewData["claims"])');

        window.__SN_URL_PREFIX__ = '/SimplesNacional';
        window.__ANALISE_API_URL__ = '@ViewData["ApiAnalise"]';
        window.__FISCALIZACAO_API_URL__ = '@ViewData["ApiFiscalizacao"]';
        window.__DTE_API_URL__ = '@ViewData["ApiDTE"]';
        window.__IMPORTACAO_API_URL__ = '@ViewData["ApiImportacaoGerencial"]';
    </script>
    <script src="https://simplesnacional.aclti.com.br/static/js/sn.bundle.js?versao=@(ViewData["Versao"])"></script>
}

<div id="root"></div>
```

### Entendendo o código

No head do html precisamos carregar os estilos (css) da aplicação GSN.

```html
@section head {
    <link href="https://simplesnacional.aclti.com.br/static/css/bundle.fonts.css?versao=@(ViewData["Versao"])" rel="stylesheet" />
    <link href="https://simplesnacional.aclti.com.br/static/css/bundle.styles.css?versao=@(ViewData["Versao"])" rel="stylesheet" />
}
```

Depois precisamos armazenar os dados de autorização (token/claims) e definir as variáveis globais.

```html
@section scripts {
    <script>
        sessionStorage.setItem('authToken', '@Html.Raw(ViewData["accessToken"])');
        sessionStorage.setItem('authClaims', '@Html.Raw(ViewData["claims"])');

        window.__SN_URL_PREFIX__ = '/SimplesNacional';
        window.__ANALISE_API_URL__ = '@ViewData["ApiAnalise"]';
        window.__FISCALIZACAO_API_URL__ = '@ViewData["ApiFiscalizacao"]';
        window.__DTE_API_URL__ = '@ViewData["ApiDTE"]';
        window.__IMPORTACAO_API_URL__ = '@ViewData["ApiImportacaoGerencial"]';
    </script>
}
```

Na sequência precisamos carregar o javascript da aplicação GSN, é esse arquivo que inicia a aplicação.

```html
    <script src="https://simplesnacional.aclti.com.br/static/js/sn.bundle.js?versao=@(ViewData["Versao"])"></script>
```

Algo muito importante é a criação de um elemento **div** com **id="root"**. É nesse div que a aplicação será executada.

```html
<div id="root"></div>
```

O exemplo completo está disponível [aqui](https://github.com/arortega/simples-nacional-client-net/tree/master/exemplos/DemoGSN.Web)

_As urls utilizadas nesse documento são meramente de demonstração._

