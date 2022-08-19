`11.08.2022 10:32:34.270 *ERROR* [111.23.22.33 [1660213953976] GET /content/myProject/au/en/page1/contact-us.html HTTP/1.1] org.apache.sling.servlets.get.impl.DefaultGetServlet No renderer for extension html, cannot render resource JcrNodeResource, type=myProject/components/structure/page, superType=null, path=/content/myProject/au/en/page1/contact-us/jcr:content`

If the error.log has entries like this and the pages render as blank, probably the your site is using core components and is not present in server, if the server is AEMaaCS or is spinned up as "nosamplecontent" runmode.


