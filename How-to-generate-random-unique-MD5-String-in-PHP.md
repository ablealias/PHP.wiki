If you want to generate a random unique string for any key purpose we can use the below function,

````php
private function generateApiKey() {
    return md5(uniqid(rand(), true));
}	
````
this function returns a unique string.
