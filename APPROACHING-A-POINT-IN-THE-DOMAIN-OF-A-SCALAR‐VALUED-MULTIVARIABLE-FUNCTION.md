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

Along **PATH-1**, $x$ is less than $1$ and along **PATH-2**, $x$ is greater than $1$.