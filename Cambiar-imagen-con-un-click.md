```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	<script>
var imagen1;
var imagen2;

imagen1 =new Image
imagen1 = "https://c2.staticflickr.com/4/3351/3480286475_54215ae51e_b.jpg"
imagen2 = new Image
imagen2 = "http://36.media.tumblr.com/f0969b4d239d0975f55c8899eea5db2d/tumblr_mwy8n9HikT1rbizvco1_1280.jpg"

var i=1;



function cambiar() 
{                       
   if (i == 1)
   {
      document.images['ejemplo'].src=imagen2;
      i=2;
   }
   else 
   {
      document.images['ejemplo'].src=imagen1;
      i=1;
   }
} 

document.write(i);

	</script>
	
</head>
<body>


<img src="https://c2.staticflickr.com/4/3351/3480286475_54215ae51e_b.jpg" name="ejemplo" onClick="cambiar()"> 
	document.write(i);
</body>
</html>
```