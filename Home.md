
<?php

function randomGen($min, $max, $quantity) {
    $numbers = range($min, $max);
    shuffle($numbers);
  foreach($numbers as $key => $val){
    
        $array[$key] = (string) $val;
        $array[$key]='jjjl'.$array[$key] ; 
  
}


    return array_slice($array, 0, $quantity);
}

//print_r(randomGen(100,200,1000)); //generates 20 unique random numbers
$age=randomGen(100,200,1000);
foreach($age as $x => $x_value) {
    echo "Key=" . $x . ", Value=" . $x_value;
    echo "<br>";
}
?>