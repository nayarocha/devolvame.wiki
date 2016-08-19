# Spring Social Auth com o Twitter

### Rota na aplicação: @RequestMapping("/logintwitter")

#### 1.Criando um app no Application Management do twitter [https://apps.twitter.com/](https://apps.twitter.com/)
![](https://raw.githubusercontent.com/nayarocha/devolvame/f7627c0eef6b7f75eb204cb883d9ada4d593d1cc/src/main/docs/criandoAppTwitter.png)

#### 2.Aqui estará disponível o appSecret e appId
![](https://raw.githubusercontent.com/nayarocha/devolvame/f7627c0eef6b7f75eb204cb883d9ada4d593d1cc/src/main/docs/applicationSetting.png)

####3. Os próximos passos é igual o que foi feito na autenticação no facebook.
      *foi criado um Controller e um objeto de sessão apenas para o twitter;
      *Assim como as páginas html (twitterConnect.xhtml e twitterConnected.xhtml);

####4. A diferença esta em alguns detalhes do controller e a exibição no JSF
      *Na API do twitter já tem um método disponível para pegar a URL por inteiro da img do usuário -> getProfileImageUrl()

![](https://raw.githubusercontent.com/nayarocha/devolvame/1197c2c9d47667b9e58cabca159b5a1018148ff3/src/main/docs/TwitterController.png)

     *Então no headerLayout.xhtml é só utilizar a vaŕiável ${imgProfile}
![](https://raw.githubusercontent.com/nayarocha/devolvame/1197c2c9d47667b9e58cabca159b5a1018148ff3/src/main/docs/headerLayout.png)

![](https://raw.githubusercontent.com/nayarocha/devolvame/f7627c0eef6b7f75eb204cb883d9ada4d593d1cc/src/main/docs/loginTwiiter.png)