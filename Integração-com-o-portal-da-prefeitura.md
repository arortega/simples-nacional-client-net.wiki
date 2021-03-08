## Introdução

O GSN (Gestão do Simples Nacional) foi projetado para ser incorporado aos portais das prefeituras, potencializando assim a experiência do usuário/contribuinte que não precisa acessar outro portal para ter acesso as informações desejadas.

## Requisitos

Como a aplicação GSN é basicamente html/javascript/css basta que a prefeitura possua um portal web e que a mesma possa criar uma view que encapsule o GSN.

## Segurança

Integrações entre sistemas vem se tornando cada vez mais comum e a garantia da segurança dos dados se tornou o principal desafio.
Para isso a industria criou o protocolo OAuth que na sua versão 2 automatiza e facilita a gestão segura da integração entre sistemas.

## Setup da aplicação

Para que o GSN seja executado pelo portal da prefeitura é necessário a criação de uma view no portal da prefeitura. Essa view deve carregar alguns scripts CSS, definir algumas variáveis de ambiente que configuram o GSN e carregar um script javascript que executa a aplicação GSN.

Para auxiliar a integração criamos um exemplo em ASP.Net MVC, como usamos integração com OAuth 2 usamos nosso client GSN que facilita a obtenção to Token de acesso. Esse Token é encapsula as informações de acesso do usuário para que os sistemas envolvidos possam compartilhar a gestão de acesso aos usuários.
O client GSN está disponível via nuget package e deve ser adicionado ao projeto:

```bash
dotnet add package ACL.SimplesNacional.Client --version 0.9.1
``` 

### Controller

No exemplo criamos um controller chamado SimplesNacionalController, onde o mesmo é responsável por garantir o acesso seguro das informações,  definir alguns parâmetros que serão passados para a aplicação do GSN e ao final da parametrização abrir a view da aplicação.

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

            var token = await new SimplesNacionalClient("https://auth.aclti.com.br/", "webiss5_5915", "KacU5707*k").ObterUserToken("11111111111", "senha", claims);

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