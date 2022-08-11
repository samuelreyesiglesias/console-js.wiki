const users  = [
	new User("Alejandro", "Rodriguez", "aj@ed.team"),
	new User("Alexys", "Lozada", "alexys@ed.team")
];

console.table(users);


![image](https://user-images.githubusercontent.com/51006648/184223449-f2d4a8a0-2ba2-4d52-8f9d-68c4814c6789.png)


console.warn("Hola este es un mensaje de Warning")

![image](https://user-images.githubusercontent.com/51006648/184224055-de958a05-10dd-4fa0-894f-92f0699a6ff9.png)



console.groupCollapsed("click aquí para expandir");
console.log("ahora me puedes ver"); 
console.log("nuevo log"); 
console.log("Log detallado #3");
console.groupEnd();

![image](https://user-images.githubusercontent.com/51006648/184224428-b43dc15b-48ff-4048-98f4-efbedfd49dd1.png)



console.assert(1>2,"Hola este es una prueba de Console Assert")

![image](https://user-images.githubusercontent.com/51006648/184225231-c579e335-3e8e-4f01-85c4-497b9b5f9b17.png)



console.dir(document.head);

![image](https://user-images.githubusercontent.com/51006648/184225674-d2d74329-3a1c-4745-9e31-9d291c336403.png)



function  hello(name)  {
	console.count("Hola "  +  name);
}

hello("Alexander");
hello("Alexander");
hello("Alexander");
hello("Comunidad -");
hello("Alexander");
hello("Comunidad -");

![image](https://user-images.githubusercontent.com/51006648/184234893-f6a942c0-c912-4320-baeb-079f4a759745.png)

console.error("Ha Ocurrido un error");

![image](https://user-images.githubusercontent.com/51006648/184236539-ad2b8f30-746a-45e6-9ffe-8b8d7b0cce1b.png)



