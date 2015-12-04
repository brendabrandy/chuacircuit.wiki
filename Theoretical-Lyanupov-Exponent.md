##Related Literature

The values of the coefficients, initial condition and negative resistor were as follow [1]:

C1 = 1.0 / 9.0

C2 = 1.0

G  = 0.7

L  = 1.0 / 7.0

G(V) =  0.8 - 0.5*(v+1.0)  if   v <= 1

G(V) =  0.8 * v            if  -1 <= v <= 1

G(V) = -0.8 - 0.5*(v-1.0)  if   v >= 1 


##Methodology

After generating the data points on the attractor. We proceed to track the divergence of a point the trajectory of the attractor. We call the point that is constantly tracked the fiduciary point. A comparison point that is on a different trajectory was found base on how close it is to the fiduciary point. The distance between the two points were tracked in space until it reaches 5% of the range of the attractor. Then, another comparison point was found base on its distance and how close it was to the previous vector. A series of exponential curves were then drawn and the average lyanupov exponent was found.

##Divergence of Attractor

![](https://github.com/brendabrandy/chuacircuit/blob/master/egrowth.png?raw=true)

#Convergence of Lyanupov Exponent

red  = Literature value (lambda = 0.23)

blue = Calculated value (lambda = 0.247) 

![](https://github.com/brendabrandy/chuacircuit/blob/master/convergence.png?raw=true)

##Reference
[1] Matsumoto, T., Chua, L., & Komuro, M. (1985). The double scroll. IEEE Trans. Circuits Syst. IEEE Transactions on Circuits and Systems, 32(8), 797-818.