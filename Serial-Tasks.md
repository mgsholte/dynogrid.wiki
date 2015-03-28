* setup() - initializations of particles (no fields)
* main() - organization
* pusher - updates particles and fields
* laser - called by main to add to fields statically
* output visualization

Assignments:  
Scott: pusher  
Joel: output visualization  
Mark and Max: main(), setup(), laser  
  
main() pseudocode:  
setup()  
while(true){  
call pusher  
update grid  
write output  
}  
  
pusher pseudocode:  
for each particle {  
update 2-position and 3-momentum  
// leaving out calculating J and rho for now - particles don't influence fields  
}  
  
update grid pseudocode:  
for each grid point {  
add laser  
// not adding J and rho effects for now  
}  

