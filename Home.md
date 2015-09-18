Quantum computers are expected to have high capability and are considered                   
good candidates to replace classical cryptography and supercomputing                        
systems. Among many implementations, quantum optics systems provide a                       
promising platform to implement universal quantum computers, since they                     
link quantum computation and quantum communication in the same framework.                   
However, the modeling, analysis, and verification of quantum optics                         
systems is challenging since they exploit quantum physics laws that                         
require complex mathematical foundations. In this paper, we introduce the                   
idea of design automation for quantum circuits, where we use a powerful                     
language, higher order logic, to model and reason about quantum circuits                    
formally. The analysis and verification is conducted within a mechanized                    
theorem prover. We propose a tool structure that captures quantum models                    
built hierarchically from primitive quantum gates, which models are                         
readily available in a library. The analysis and verification of composed                   
circuits is done seamlessly based on dedicated mathematical foundations                     
formalized in the theorem prover and powerful tactics that automate most                    
of the proof process. In order to demonstrate the effectiveness of the proposed             
infrastructure, we present the formal analysis of the                                       
controlled-phase universal quantum gate circuit.                            
