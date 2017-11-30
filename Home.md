I tried to use your sketchfab download script but it's not working anymore. Do you know how to make it work again ?

I change some things but I still have a error "view3D is not defined"

here for the path :
/^https?://(www\.)?sketchfab\.com/models/.*$/

and here for the button :
var button = getElementByXpath('//*[@class="container"]');
var div=document.createElement("div");
div.innerHTML='<a class="order-model" id="downloadOBJ"><span>Download .OBJ</span></a>';
div.addEventListener ("click", dlOBJ , false);
button.appendChild(div);
})();

Thanks a lot ! 
