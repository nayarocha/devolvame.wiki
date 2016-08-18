# Spring Social Auth com o Facebook

Ok, ok! Chegou a hora do vamos ver. Vamos ver o que? a nossa aplicação autenticando-se com o FACEBOOK! SHOWKIROW! o/ ~õ~ 

Passo 1: Crie uma app no facebook developers: https://developers.facebook.com/

![](http://calendar.teamup.com/wp-content/uploads/2016/06/Facebook-Developers-Add-a-new-app.jpg)

Passo 2: Você deve ter um app semelhante a este, com AppID e App Secret: 

![](https://goldplugins.com/wp-content/uploads/2013/07/ss5-e1421866641651.png)

sendo assim, vamos pro ... 

Passo 3: **application.properties**, adicione ao seu projeto o seguinte: 

### _spring.social.facebook.appId="xxxxxxxx"_
### _spring.social.facebook.appSecret="xxxxxxxx"_

Passo 4: Bora agora criar o nosso controle bonitão para o nosso projeto, vamos chama-lo de **HelloController**: 

package hello;

import javax.inject.Inject;

import org.springframework.social.connect.ConnectionRepository;
import org.springframework.social.facebook.api.Facebook;
import org.springframework.social.facebook.api.PagedList;
import org.springframework.social.facebook.api.Post;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;

@Controller
@RequestMapping("/")
public class HelloController {

    private Facebook facebook;
	private ConnectionRepository connectionRepository;

    @Inject
    public HelloController(Facebook facebook, ConnectionRepository connectionRepository) {
        this.facebook = facebook;
		this.connectionRepository = connectionRepository;
    }

    @RequestMapping(method=RequestMethod.GET)
    public String helloFacebook(Model model) {
        if (connectionRepository.findPrimaryConnection(Facebook.class) == null) {
            return "redirect:/connect/facebook";
        }

        model.addAttribute("facebookProfile", facebook.userOperations().getUserProfile());
        PagedList<Post> feed = facebook.feedOperations().getFeed();
        model.addAttribute("feed", feed);
        return "hello";
    }

}

![](https://photos-4.dropbox.com/t/2/AACdCoLtReMskgrQeiU38CwiZy05rjOxnplf1B7zfqa_xQ/12/497795889/png/32x32/1/_/1/2/Screenshot%202016-08-18%2018.20.47.png/EOyamIUEGLFDIAIoAg/nFXTbSXQUqIIZgRgNyafw37bSWSdID_ap3VQFeFOlWA?size=2048x1536&size_mode=3)

Se deu tudo certo ... ### SHOWKIROW!!! TUDO SHOW!

Passo 5: Bora criar o template **Hello.xhtml**


    <img th:if="${userID}" 
         th:src="'http://graph.facebook.com/'+ ${userID} + '/picture'"/>  
    <span th:text="${facebookProfile.name}">You only live once</span>

Passo 6: Se tudo ta dando bom, bora simbora continuar, porque jaja vai chegar o gran finale. Conhece doido! Let's Go fazer o resto dos template: **facebookConnect** e **facebookConnected** ... 

Para o **facebookConnect**, nosso template será um botão, para realizarmos a autenticação:

    
       <p>Clique no botão para se conectar autenticar-se com sua conta do Facebook!!!</p>
    
       <p><button type="submit">Entrar com o Facebook</button></p>

Para o **facebookConnected**, faremos o seguinte redirecionamento: 
       
       <p>Você está conectado com sua conta do FACEBOOK! </p>
    
       <p>Clique <a href="/">aqui</a> para ver seus dados. </p>

Agora só faltou um detalhe, esqueci de falar para adicionar as dependências que iremos utilizar ao **pom.xml** ... então fica ai o esquema: 

Passo 7: 

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-thymeleaf</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.social</groupId>
            <artifactId>spring-social-facebook</artifactId>
        </dependency>

uhuuull, agora é só compilar o projeto e soltar o dedo no PLAY!!! Mão pra cima |o/ e rezar pra da bom!


SHOWKIROW é isso ai!!! 

![](http://clubedosgeeks.com.br/wp-content/uploads/2016/01/funcionou.gif)
 