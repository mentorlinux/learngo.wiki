Arrays are mostly not used directly.

We will see the different ways in which you can create arrays in Golang.

## Method 1

`var x [4]int  // creates an array of 4 integers initialized to zero by default.`

## Method 2

`var x = [4]int {10, 20, 30, 40} // creates an array of 4 ints with assigned values.`

## Method 3 sparse array

`var x = [12]int{10, 5: 40, 50, 10: 100, 110}` 

The above array can be expanded as [10, 0, 0, 0, 0, 40, 50, 0, 0, 0, 100, 110]
So what we mean by saying "5: 40" is that, at index 5 place 40. similarly 10: 100 
means that we put 100 at index value 10. 
As you can see other places where dont put any value is replaced by 0. this is called as sparce array.

## Method 4 direct literals 

`var x = [...] int {10, 20, 30, 40, 50, 60}`

# Array comparison 
One can compare arrays using == or !=

`var a = [3]int{10, 20, 30}                                                                                                                            
 var b = [3]int{10, 20, 30}                                                                                                                  
 fmt.Println(a == b) // prints true` 


***
# Points to remember
1. Golang only has 1D arrays, but can simulate multidimensional arrays
``