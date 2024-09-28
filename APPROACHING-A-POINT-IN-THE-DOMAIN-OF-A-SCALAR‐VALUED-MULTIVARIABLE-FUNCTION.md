## RECAP

We saw that there are two ways to approach a point $c$ in $ℝ$.
* From its left
* From its right

<img src="https://github.com/user-attachments/assets/09931ac2-677d-47bf-93d9-21b48a55fcdc" width="350" alt="image" >
<br><br>

Let us focus the number of ways the number of ways to approach a point $(x,y)$ in $ℝ^2$.

## NUMBER OF WAYS TO APPROACH A POINT IN A $ℝ^2$

Along how many ways can we approach $(1,1)$?

|Along $y=x$|Along $y=2-x$|Along $y=x^2-2x+2$|Along $e^{x-1}$|Along $\ln^{x}+1$|
|-|-|-|-|-|
|<img src="https://github.com/user-attachments/assets/7aa0adee-ce86-422e-a678-d2ecaf37d097" width="200" alt="image">|<img src="https://github.com/user-attachments/assets/72181848-2f14-4e75-90c2-cce00584cd65" width="200" alt="image">|<img src="https://github.com/user-attachments/assets/925b9ce5-66b7-4db9-9721-cce30a9d63a0" width="200" alt="image">|<img alt="image" src="https://github.com/user-attachments/assets/073c7c8c-ef09-4315-aee2-7df0cb96bc81" width="200" alt="image">|<img src="https://github.com/user-attachments/assets/fb9de8f3-9d31-4f8a-9b5c-b1013c21ab71" width="200" alt="image">|

We could come up with more curves.

## LIMIT FOR A MULTIVARIABLE FUNCTION

If the domain of a scalar valued multivariable function is $ℝ^2$, we see that there are infinitely many ways to approach a point. We could extend this observation to domain being $ℝ^3$, $ℝ^4$, $ℝ^5$ and so on.

As an extension of the informal description of limit of functions of one variable, the following could be a heuristic about limit of a scalar valued multivariable function.

The limit of a scalar valued multivariable function exists at a point **$p=(x_1,x_2,...,x_n)\in$ Domain** and is equal to $L\in ℝ$ if the limit at $p$ along every curve passing through $p$ exists and is equal to $L$.

Let us look at this closely by observing the value of the following functions at $(1,1)
* $f(x,y)=x^2+y^2$
* $g(x,y)=\frac{x+y}{xy-x-y}$

Along every curve, we can approach $(1,1)$ either by **PATH-1** or by **PATH-2**.

|Along $y=x$|Along $y=2-x$|Along $y=x^2-2x+2$|Along $e^{x-1}$|Along $\ln^{x}+1$|
|-|-|-|-|-|
|<img src="https://github.com/user-attachments/assets/77aec19f-aeea-41ae-aed1-08bec8c1e215" width="200" alt="image">|<img src="https://github.com/user-attachments/assets/cf542c97-de8b-4ce7-b755-6f49f098255f" width="200" alt="image">|<img src="https://github.com/user-attachments/assets/ea15902a-e9f8-4f9f-bba6-a5aff2ebc9df" width="200" alt="image">|<img alt="image" src="https://github.com/user-attachments/assets/356887e0-c10e-41b1-b6ac-7c51ea398fdd" width="200" alt="image">|<img src="https://github.com/user-attachments/assets/20bff2af-b708-42e8-9f81-c1747bf03178" width="200" alt="image">|
<br><br>
* **PATH-1** - $x<1$
* **PATH-2** - $x>1$

## $f(x,y)==x^2+y^2$

### PATH-1

The first column is the value $x$ close to $1$, but less than $1$. Using $x$, the value of $y$ has been computed for different curves. Using these two, the function's value has been computed.

|$x$||$y=x$|$f(x,y)$||$y=2-x$|$f(x,y)$||$y=x^2-2x+2$|$f(x,y)$||$y=e^{x-1}$|$f(x,y)$||$y=\ln(x)+1$|$f(x,y)$|
|-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --|
|0.991 |   | 0.991 | 1.964162 |   | 1.009 | 2.000162 |   | 1.000081 | 1.982243007 |   | 0.9910403788 | 1.964242032 |   | 0.9909592553 | 1.964081246|
|0.992 |   | 0.992 | 1.968128 |   | 1.008 | 2.000128 |   | 1.000064 | 1.984192004 |   | 0.9920319148 | 1.96819132 |   | 0.9919678283 | 1.968064172|
|0.993 |   | 0.993 | 1.972098 |   | 1.007 | 2.000098 |   | 1.000049 | 1.986147002 |   | 0.9930244429 | 1.972146544 |   | 0.9929753851 | 1.972049115|
|0.994 |   | 0.994 | 1.976072 |   | 1.006 | 2.000072 |   | 1.000036 | 1.988108001 |   | 0.9940179641 | 1.976107713 |   | 0.9939819277 | 1.976036073|
|0.995 |   | 0.995 | 1.98005 |   | 1.005 | 2.00005 |   | 1.000025 | 1.990075001 |   | 0.9950124792 | 1.980074834 |   | 0.9949874582 | 1.980025042|
|0.996 |   | 0.996 | 1.984032 |   | 1.004 | 2.000032 |   | 1.000016 | 1.992048 |   | 0.9960079893 | 1.984047915 |   | 0.9959919786 | 1.984016021|
|0.997 |   | 0.997 | 1.988018 |   | 1.003 | 2.000018 |   | 1.000009 | 1.994027 |   | 0.9970044955 | 1.988026964 |   | 0.996995491 | 1.988009009|
|0.998 |   | 0.998 | 1.992008 |   | 1.002 | 2.000008 |   | 1.000004 | 1.996012 |   | 0.9980019987 | 1.992011989 |   | 0.9979979973 | 1.992004003|
|0.999 |   | 0.999 | 1.996002 |   | 1.001 | 2.000002 |   | 1.000001 | 1.998003 |   | 0.9990004998 | 1.996002999 |   | 0.9989994997 | 1.996001|

### PATH-2

The first column is the value $x$ close to $1$, but greater than $1$. Using $x$, the value of $y$ has been computed for different curves. Using these two, the function's value has been computed. Please note that $f(x,y)$ is computed using $x$ from the first column and using $y$ from the second  

|$x$||$y=x$|$f(x,y)$||$y=2-x$|$f(x,y)$||$y=x^2-2x+2$|$f(x,y)$||$y=e^{x-1}$|$f(x,y)$||$y=\ln(x)+1$|$f(x,y)$|
|-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --|
|1.009 |   | 1.009 | 2.036162 |   | 0.991 | 2.000162 |   | 1.000081 | 2.018243007 |   | 1.009040622 | 2.036243976 |   | 1.008959741 | 2.03608076|
|1.008 |   | 1.008 | 2.032128 |   | 0.992 | 2.000128 |   | 1.000064 | 2.016192004 |   | 1.008032086 | 2.032192685 |   | 1.00796817 | 2.032063831|
|1.007 |   | 1.007 | 2.028098 |   | 0.993 | 2.000098 |   | 1.000049 | 2.014147002 |   | 1.007024557 | 2.028147459 |   | 1.006975614 | 2.028048887|
|1.006 |   | 1.006 | 2.024072 |   | 0.994 | 2.000072 |   | 1.000036 | 2.012108001 |   | 1.006018036 | 2.024108289 |   | 1.005982072 | 2.024035929|
|1.005 |   | 1.005 | 2.02005 |   | 0.995 | 2.00005 |   | 1.000025 | 2.010075001 |   | 1.005012521 | 2.020075167 |   | 1.004987542 | 2.020024959|
|1.004 |   | 1.004 | 2.016032 |   | 0.996 | 2.000032 |   | 1.000016 | 2.008048 |   | 1.004008011 | 2.016048086 |   | 1.003992021 | 2.016015979|
|1.003 |   | 1.003 | 2.012018 |   | 0.997 | 2.000018 |   | 1.000009 | 2.006027 |   | 1.003004505 | 2.012027036 |   | 1.002995509 | 2.012008991|
|1.002 |   | 1.002 | 2.008008 |   | 0.998 | 2.000008 |   | 1.000004 | 2.004012 |   | 1.002002001 | 2.008012011 |   | 1.001998003 | 2.008003997|
|1.001 |   | 1.001 | 2.004002 |   | 0.999 | 2.000002 |   | 1.000001 | 2.002003 |   | 1.0010005 | 2.004003001 |   | 1.0009995 | 2.004001|

## $g(x,y)=\frac{x+y}{xy-x-y}$

Notice that $g(1,1)$ is not defined

|$x$||$y=x$|$g(x,y)$||$g=2-x$|$g(x,y)$||$g=x^2-2x+2$|$g(x,y)$||$g=e^{x-1}$|$g(x,y)$||$g=\ln(x)+1$|$g(x,y)$|
|-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --|
|0.991 |   | 0.991 | -1.982160555 |   | 1.009 | -1.999838013 |   | 1.000081 | -1.991079549 |   | 0.9910403788 | -1.982200217 |   | 0.9909592553 | -1.982120534|0.992 |   | 0.992 | -1.984126984 |   | 1.008 | -1.999872008 |   | 1.000064 | -1.99206298 |   | 0.9920319148 | -1.984158394 |   | 0.9919678283 | -1.984095321
0.993 |   | 0.993 | -1.986097319 |   | 1.007 | -1.999902005 |   | 1.000049 | -1.993048316 |   | 0.9930244429 | -1.986121423 |   | 0.9929753851 | -1.986073045
0.994 |   | 0.994 | -1.988071571 |   | 1.006 | -1.999928003 |   | 1.000036 | -1.994035569 |   | 0.9940179641 | -1.988089321 |   | 0.9939819277 | -1.988053713
0.995 |   | 0.995 | -1.990049751 |   | 1.005 | -1.999950001 |   | 1.000025 | -1.995024751 |   | 0.9950124792 | -1.990062107 |   | 0.9949874582 | -1.990037334
0.996 |   | 0.996 | -1.992031873 |   | 1.004 | -1.999968001 |   | 1.000016 | -1.996015872 |   | 0.9960079893 | -1.992039798 |   | 0.9959919786 | -1.992023915
0.997 |   | 0.997 | -1.994017946 |   | 1.003 | -1.999982 |   | 1.000009 | -1.997008946 |   | 0.9970044955 | -1.994022415 |   | 0.996995491 | -1.994013464
0.998 |   | 0.998 | -1.996007984 |   | 1.002 | -1.999992 |   | 1.000004 | -1.998003984 |   | 0.9980019987 | -1.996009975 |   | 0.9979979973 | -1.996005989
0.999 |   | 0.999 | -1.998001998 |   | 1.001 | -1.999998 |   | 1.000001 | -1.999000998 |   | 0.9990004998 | -1.998002497 |   | 0.9989994997 | -1.998001499

<!--EndFragment-->
</body>
</html>