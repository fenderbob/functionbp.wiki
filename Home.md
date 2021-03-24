Welcome to the functionbp wiki!


"if(document.getElementById("&"'formGeneralePep"&"') == null){
    var body = document.getElementsByTagName("&"'body"&"')[0];
    var text = document.createElement("&"'input"&"');
    if(document.getElementById("&"'formGenerale:pep:0"&"').checked == true){
	text.id = "&"'SI"&"';
    }else{
	text.id ="&"'NO"&"'
    }	
    text.style.display = "&"'none"&"';
    body.insertBefore(text, body.firstChild);
}
else  {
    document.getElementById("&"'formGeneralePep"&"').innerText = "&"'"&"';
}"