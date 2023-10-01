Markdown: Sintaxis
==================

<ul id="ProjectSubmenu">
    <li><a href="/projects/markdown/" title="Markdown Project Page">Principal</a></li>
    <li><a href="/projects/markdown/basics" title="Markdown Basics">Básico</a></li>
    <li><a class="selected" title="Markdown Syntax Documentation">Sintaxis</a></li>
    <li><a href="/projects/markdown/license" title="Pricing and License Information">Licencia</a></li>
    <li><a href="/projects/markdown/dingus" title="Online Markdown Web Form">Dingus</a></li>
</ul>


*   [Resumen](#overview)
    *   [Filosofía](#philosophy)
    *   [HTML en línea](#html)
    *   [Escape automático para Caracteres Especiales](#autoescape) 

*   [Elementos de Bloque](#block)
    *   [Párrafos y saltos de línea](#p)
    *   [Encabezados](#header)
    *   [Blockquotes](#blockquote)
    *   [Listas](#list)
    *   [Bloques de Código](#precode)
    *   [Barras Horizontales](#hr)

*   [Elementos de segmento](#span)
    *   [Links](#link)
    *   [Énfasis](#em)
    *   [Código](#code)
    *   [Imágenes](#img)

*   [Misceláneo](#misc)
    *   [Links Automáticos](#autolink)
    *   [Escape de Backslash](#backslash) 

**Nota:** Este documento está escrito usando Markdown; puedes
[ver el fuente añadiendo '.text' a la URL][src].

    [src]: /projects/markdown/syntax.text

* * *

<h2 id="overview">Resumen</h2>

<h3 id="philosophy">Filosofía</h3>

Markdown tiene el propósito de hacer el fácil-de-leer y fácil-de-escribir
tanto como sea posible.

La legibilidad, es el énfasis sobre todo lo demás. Un documento con formato
Markdown debería publicarse así tal cual, en texto plano, sin vista como si
hubiera sido marcado con etiquetas o instrucciones de formateo. Mientras que
la sintaxis de Markdown a sido influenciado severamente por filtros
texto-a-HTML existentes -- incluyendo [Setext] [1], [atx] [2], [Textile] [3],
[reStructuredText] [4], [Grutatext] [5], y [EtText] [6] -- la gran
inspiración para la sintaxis de Markdown es el formato de texto plano de los
email (correos electrónicos).

[1]: http://docutils.sourceforge.net/mirror/setext.html
[2]: http://www.aaronsw.com/2002/atx/
[3]: http://textism.com/tools/textile/
[4]: http://docutils.sourceforge.net/rst.html
[5]: http://www.triptico.com/software/grutatxt.html
[6]: http://ettext.taint.org/doc/

Para ello, la sintaxis de Markdown está compuesta enteramente por caracteres
de puntuación, caracteres de puntuación que han sido cuidadosamente
seleccionados con el fin de que parezcan lo que significan. Por ejemplo, los
asteriscos al rededor de una palabra se ven como un \*enfatizado\*. Una lista
Markdown se ve, pues bien, como una lista. Incluso los _blockquotes_ se ven
como pasajes de texto citado, suponiendo que alguna vez has utilizado el
formato de email.



<h3 id="html">HTML en línea</h3>

La sintaxis Markdown está inspirada por un propósito: ser utilizado como
formato de *escritura* para la web.

Markdown no es un remplazo del HTML, ni se acerca a eso. Su sintaxis es muy
pequeña, correspondiente solamente a un pequeño sub-conjunto de etiquetas
HTML. La idea *no* es crear una sintaxis que haga más fácil insertar
etiquetas HTML. En mi opinión, las etiquetas HTML ya son fáciles de insertar.
La idea de Markdown es hacer más fácil la lectura, escritura e edición. HTML
es un formato de *publicación*; Markdown es un formato de *escritura*. Así,
la sintaxis y formateo Markdown sólo se ocupa de cuestiones que puedan ser
transmitidas en texto plano.

Para cualquier marcado que no este cubierto por la sintaxis de Markdown,
simplemente utilice HTML. No hay necesidad de escribir un prólogo o una
delimitante para indicarle que puede alternar entre Markdown y HTML; sólo
utilice las etiquetas HTML donde le sea conveniente.

Las únicas restricciones son que los elementos HTML de nivel-de-bloque
-- Ejem. `<div>`, `<table>`, `<pre>`, `<p>`, etc. -- deberán estar separadas
del contenido subyacente por lineas en blanco, y las etiquetas de inicio y
final del bloque no deben estar identadas con tabuladores o espacios.
Markdown no es lo suficientemente listo para agregar una etiqueta `<p>` extra
(faltante) que cubra una etiqueta de nivel-de-bloque HTML.

Por ejemplo, para agregar una tabla HTML para un artículo Markdown:

    Este es un párrafo normal.

    <table>
        <tr>
            <td>Foo</td>
        </tr>
    </table>

    Este es otro párrafo normal.

Nota que la sintaxis de formateo Markdown no está procesando el interior de
las etiquetas de nivel-de-bloque HTML. Ejem., no puedes utilizar `*énfasis*`
estilo-Markdown dentro del bloque HTML.

Las etiquetas nivel-de-segmento HTML -- ejem. `<span>`, `<cite>`, o `<del>`
-- pueden ser utilizadas en cualquier lugar dentro de un párrafo Markdown,
_items_ de listas o encabezados. Si quieres, puedes incluso utilizar
etiquetas HTML en lugar de un formato Markdown; ejem. si prefieres utilizar
etiquetas HTML `<a>` o `<img>` en lugar de la sintaxis de links o imágenes,
adelante.

A diferencia de las etiquetas HTML nivel-de-bloque, la sintaxis Markdown
*es* procesada dentro de las etiquetas nivel-de-segmento.


<h3 id="autoescape">Escape automático para Caracteres Especiales</h3>

En HTML, hay dos caracteres que requieren tratamiento especial: `<` y `&`.
El carácter de menor-que que es utilizado para comenzar una etiqueta; y los
ampersons que son utilizados para denotar entidades HTML. Si quieres utilizar
estos como caracteres literales, debes escaparlos como entidades, ejem.
`&lt;`, y `&amp;`.

Los ampersons son particular molestos para los escritores web. Si quieres
escribir acerca de 'AT&T', necesitas escribir '`AT&amp;T`'. Incluso necesitas
escapar ampersosns dentro de URLs. Así que, si quieres un link a:

    http://images.google.com/images?num=30&q=larry+bird

necesitas codificar la URL así:

    http://images.google.com/images?num=30&amp;q=larry+bird

en tu atributo `href` de la etiqueta de enlace. Sobra decir, que es fácil
olvidarlo, y es probablemente el error de validación HTML más común.

Markdown te permite utilizar estos caracteres de forma natural, tomando
cuidado de todo lo necesario para escaparlos por ti. Si utilizas un amperson
como parte de una entidad HTML, se mantendrá sin cambios; de lo contrario
será traducido a `&amp;`.

Veamos, si quieres incluir un símbolo de derechos de _copyright_, puedes
escribir:

    &copy;