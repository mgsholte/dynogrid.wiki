* setup() - initializations of particles (no fields)
* main() - organization
* pusher - updates particles and fields
* laser - called by main to add to fields statically
* output visualization

main() pseudocode:  
setup()  
while(true){  
add laser  
call pusher  
write output  
}  
  
Assignments:  
Scott: pusher  
Joel: output visualization  
Mark and Max: main(), setup(), laser