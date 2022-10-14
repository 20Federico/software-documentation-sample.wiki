#Markdown syntax   

## Table of content
When a document is long it's difficult to find informations. To create a link to a specific part of your doc, write as a normal link but inside the link, write #, followed by the title, replacing spaces with - . ex. -> (#title-name)  
1. [Headings](#Heading-1)
2. [Text Emphasis](#Text-Emphasis)
3. [Tables](#Tables)
4. [Links](#Links)
5. [Images](#Images)
6. [Escaping](#Escaping)

## Headings
# Heading-1
## Heading-2
### Heading-3
#### Heading-4
##### Heading-5
###### Heading-6

***
## Text Emphasis

1. **This text is bold**
2. _This text is Italic_
3. `This text is code`
> This is a quote

***
## Tables

- Table:
    - This is an example

| col | col | col |
--- | --- | ---
| col1 Text | col-2 Text | col-3 Text |
| col1 Text | col-2 Text | col-3 Text |

***

## Links
Markdown has two types of links: inline and reference.   
- inline -> [GitHub](https://github.com/)   
- reference -> [[Home|Home]]   
- If you want to create a link that displays the actual URL, markdown allows you to quickly wrap the URL in < and > to do so. For example: <https://github.com/>.
- You can also link an email and it will automatically open the mailing app with the linked mail as the receiver: [mail.example@gmail.com](mailto:mail.example@gmail.com)

## Images:   
To use an image in the wiki you need to:
1. Go to code section in your project
2. Upload and commit the image
3. Copy the url to the image
4. Go to wiki
5. edit the page
6. insert the url reference to the image   

![default user ](https://github.com/20Federico/software-documentation-sample/blob/main/default_user.png)

***
## Escaping

If you want to use a special Markdown character in your document (such as displaying literal asterisks), you can escape the character with the backslash (\). Markdown will ignore the character directly after a backslash. -> \*

***
## Youtube Videos
<div align="left">
  <a href="https://www.youtube.com/watch?v=ZG-HrgOeEXA&ab_channel=LaFisicaCheCiPiace">
    <img src="https://www.youtube.com/watch?v=ZG-HrgOeEXA&ab_channel=LaFisicaCheCiPiace/0.jpg" style="width:100%;">
  </a>
</div>
