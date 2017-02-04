#_Curso-git-2017_     
###Como usar Wiki en github.

El uso  de una **Wiki** en github es poder compartir información/documentación más detallada sobre nuestro repositorio.
En cambio un archivo **README.md**, sólo describe una sencilla información de este mismo.

Y con la ayuda de **Markdown** nos permite crear archivos con una sintaxis sencilla que al mostrarla en la wiki el contenido de esta es mas amigable para el usuario. 


###Primeros pasos
Hay dos formas de manejar y editar la wiki
* [Con interfas en línea.](#Enlinea)
* [Localmente con la aplicación para escritorio o lineas de comando.](#comando)  

---------------
<h4 name="Enlinea">Con interfas en linea</h4>
1 | Abres  la pagina de tu repositorio  
2 | Te diriges a la pestaña que dice wiki  
 ![wiki](https://github.com/orihime1356/info-git/blob/master/imagenes/pwiki.jpg)  
3 | Das clic en **Add page**  


_¡listo!_ ahora puedes agregar la sintaxis de markdown y ver como va quedando.

<h4 name="comando">Localmente con la aplicación para escritorio o lineas de comando</h4>
Para la aplicación del escritorio basta con clonaro, lo mismo para la linea de comandos con la siguiente sintaxis:
~~~~~~
$ git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.wiki.git
~~~~~~  


En este se crea una nueva carpeta llamada  **_turepositorio_.wiki**  
En esta carpeta se pueden crear mas páginas al igual que con la interfas grafica

------  
Como se ve la visualización es como una pagina web y se pueden agregar links,imagenes y emojis(:+1: :sa: :package: ).etc.
También se puedes agregar footers y barras laterales asi como paginas nuevas.  
Cada cambio que hayas realizado se guarda el historia de estos como cuando se hacen cambios con los archivos del repositorio junto con su comenatio de cambio.  

Páginas consultadas :  
+ [https://help.github.com/articles/about-github-wikis/](https://help.github.com/articles/about-github-wikis/)  
+ [http://daringfireball.net/projects/markdown/syntax#link](http://daringfireball.net/projects/markdown/syntax#link)  
+ [http://joedicastro.com/pages/markdown.html#mark11](http://joedicastro.com/pages/markdown.html#mark11)  
+ [https://help.github.com/articles/adding-and-editing-wiki-pages-locally/](https://help.github.com/articles/adding-and-editing-wiki-pages-locally/)  



