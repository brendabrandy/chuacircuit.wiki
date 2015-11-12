# Chua’s Circuit

Group Members: Cory Nezin, Brenda So

Advisor: Professor Alan Wolf, Professor Anita Raja

Current Status: Finished writing ODE for Chua's circuits in python

## Introduction
 
![Diagram of Chua's circuit](http://www.chuacircuits.com/img/chuas_circuit_diagram.png)

_Fig 1. Chua’s Circuit_

Chua’s circuit is commonly studied circuit. Its popularity comes from the fact that it is easy to construct and that multiple initial conditions could give rise to chaos. In analysis, the voltage going through the capacitors and the current going through the inductor is investigated because capacitors tends to hinder changes in voltage and inductors tend to hinder changes in current. The Lyanupov exponent of Chua’s circuit could be determined by multiple methods, including orbit separation and continuous Gram-Schmidt orthonormalization. To experimentally determine the lyanupov exponent, numerical analysis methods could be used. 


## Aim
-	Graph the attractor of Chua’s Circuit 
-	Determine the values of capacitors and inductors that give rise to chaotic conditions
-	Find the Lyanupov exponent of Chua’s Circuit under different constraints 
-	Obtain experimental data from Chua’s Circuit and compare the results with theoretical values.

##Related Topics 
-	2D and 3D visualization of data
-	Ordinary Differential Equations with more than one variable
-	Eigenvalues and Eigenfunctions
-	Adaptive step size
-	Smoothening Noisy Data
-	Matrices


##Evaluation 
Since Chua’s circuit is one of the most studied chaotic circuits, there is a lot of literature and academic studies that determines the Lyanupov exponent at different conditions of Chua’s circuit. Hence, these studies could be compared with our graphical results and Lyanupov exponent to see whether our program computes the correct result for Chua’s circuit.

To evaluate the Lyanupov exponent determined by experimental data, we could compare the Lyanupov exponents obtained theoretically and experimentally to see whether they are significantly different.

##Demo
-	The graphs of the attractors 
-	List of values in which a chaotic situation is found (Lyanupov’s exponent is greater than zero)
-	Comparison between theoretical and experimental attractors
-	Comparison between theoretical and experimental Lyanupov exponent

##Low Hanging Fruits and Mitigation Strategies
One of the challenges we might face is to obtain the experimental data. The instrument used to obtain experimental data might not be accurate, hence if possible, we could borrow Professor Wolf’s chaotic circuit set instead of setting up and calibrating the circuit ourselves. 

In case if experimental data could not be obtained, we would stick to finding the theoretical values of Lyanupov’s Exponent only and finding the list of values in which a chaotic situation arise. 

##Timeline
November 14 – Obtain graphs of attractors 

November 21 – Theoretically determined the Lyanupov exponent

November 28 – Experimentally determined the Lyanupov exponent

December 11 – Final Project Presentation

##Division of Labour
Brenda So
-	Write a program to graph the attractor of Chua’s Circuit
-	Determine the values of capacitors and inductors that give rise to chaotic circuit
-	Find Lyanupov exponent theoretically

Cory Nezin
-	Set up the experiment to obtain experimental data from Chua’s Circuit
-	(If necessary), smoothen the data and compare the experimental data with theoretical values.
-	Find Lyanupov exponent experimentally 