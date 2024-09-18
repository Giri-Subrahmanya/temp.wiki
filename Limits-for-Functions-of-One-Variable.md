To understand the concept of limits for multivariable functions, let us have a look at the limits of functions of one variable.

## OPEN INTERVAL
An open interval about "c" is given by $(d-\delta,c+\delta)$, where $\delta$ is some real number.

An open interval about $5$ for $\delta = 2$ is $(3,7)$.

<img src="https://github.com/user-attachments/assets/c69a067a-5024-429f-814e-d9b1b80702e5" width="650" alt="image" >


## **INFORMAL DESCTRIPTION**
A function $f(x)$ is defined on an open interval about $c$, except possibly at $c$. If the value of $f(x)$ is sufficiently close to $L$ for all $x$ sufficiently close to $c$, then we say that $f$ approaches **limit** $L$ as $x$ approaches $c$. It is given as follows:

$$\lim_{x \rightarrow c} f( x) =L$$

There are two ways to approach $c$,
* from its left
* from its right

<img src="https://github.com/user-attachments/assets/09931ac2-677d-47bf-93d9-21b48a55fcdc" width="350" alt="image" >
<br><br>

Let us look at two functions and observe the value of $f(x)$ as $x$ becomes sufficiently close to $3$.

## $f(x)=(x-3)^2+1$

Let us look at the value of $f(x)$ when $x$ is sufficiently close to $c$, where $c=3$.

### From the Left

|x | 2.91 | 2.92 | 2.93 | 2.94 | 2.95 | 2.96 | 2.97 | 2.98 | 2.99|
|-|-|-|-|-|-|-|-|-|-|
|**f(x)** | **1.0081** | **1.0064** | **1.0049** | **1.0036** | **1.0025** | **1.0016** | **1.0009** | **1.0004** | **1.0001**|


### From the Right
|x|3.09 | 3.08 | 3.07 | 3.06 | 3.05 | 3.04 | 3.03 | 3.02 | 3.01|
|-|-|-|-|-|-|-|-|-|-|
|**f(x)** | **1.0081** | **1.0064** | **1.0049** | **1.0036** | **1.0025** | **1.0016** | **1.0009** | **1.0004** | **1.0001**|


From both the sides, we can see that the value of $f(x)$ is sufficiently close to $1$ as $x$ becomes sufficiently to $3$.


## $g(x)=\frac{|x-3|}{x-3}$

### From the Left


|x | 2.91 | 2.92 | 2.93 | 2.94 | 2.95 | 2.96 | 2.97 | 2.98 | 2.99|
|-|-|-|-|-|-|-|-|-|-|
|**g(x)** | **-1**| **-1**| **-1**| **-1**| **-1**| **-1**| **-1**| **-1**| **-1**|

### From the Right
|x|3.09 | 3.08 | 3.07 | 3.06 | 3.05 | 3.04 | 3.03 | 3.02 | 3.01|
|-|-|-|-|-|-|-|-|-|-|
|**g(x)** | **1** | **1**| **1**| **1**| **1**| **1**| **1**| **1**| **1**| **1**|

From the left, we can see that $g(x)$ is $-1$ when $x$ is sufficiently close to $3$.

From the right, we can see that $g(x)$ is $1$ when $x$ is sufficiently close to $3$.

## OBSERVATIONS

The function $f(x)=(x-3)^2+1$ satisfied the informal description of limit. The value of $f(x)$ was sufficiently close to $1$ for all $x$ sufficiently close to $3$. Therefore,

$$\lim_{x\rightarrow 3} f(x) = \lim_{x\rightarrow 3} (x-3)^2+1=1$$

The function $g(x)=\frac{|x-3|}{x-3}$ did not satisfy the informal description of limit. When $x$ was sufficient close to $3$, the value of $g(x)$ was not sufficiently close to any "single" $L\in ℝ$. Therefore, $\lim_{x\rightarrow 3}g(x)$ does not exist.

To understand this in a better way, let us look at the graph of these two functions.

<table>
<tr>
<td>$f(x)=(x-3)^2+1$</td> <td>$g(x)=\frac{|x-3|}{x-3}$</td$
</tr>
<tr>
<td>
<img src="https://github.com/user-attachments/assets/599af988-0117-4ff1-a3d6-28fe3c8a236f" width="200" alt="image">
</td> 
<td><img src="https://github.com/user-attachments/assets/90b33dd9-b1b5-4793-8e70-22d0ed389325" width="200" alt="image"> 
</td$
</tr>
</table>

<br>

On taking a closer look at $g(x)=\frac{|x-3|}{x-3}$, we can see that the following are true:
* From the left, $g(x)$ is $-1$ for all $x$ sufficiently close to $3$.
* From the right, $g(x)$ is $1$ for all $x$ sufficiently close to $3$.

These two observations will help us in defining "Left Limit" and "Right Limit". Before looking at these, let us understand how close is "sufficiently close".

## SUFFICIENTLY CLOSE

A function $f(x)$ is sufficiently close to $L$ for all $x$ sufficiently close to $c$ if, _**for every**_ number $\epsilon >0$, there exist a corresponding number $\delta >0$ such that $|f(x)-L|<\epsilon$ whenever $0<|x-c|<\delta$.

To understand this, let us look at $f(x)=(x-3)^2+1$. We saw that $f(x)$ was getting closer to $1$ when $x$ was becoming closer to $3$.

Taking $L=1$, let us see if there exist a $\delta >0$ corresponding to different $\epsilon >0$ such that $|f(x)-1|<\epsilon$ whenever $0<|x-3|<\delta$.

### If $\epsilon =0.5$


$$\begin{matrix} 
|f(x) - 1| < 0.5 \\
|((x - 3)^2+1) - 1| < 0.5 \\
|(x-3)^2|<0.5 \\
\end{matrix}$$

Since $(x-3)^2$ is always greater than or equal to zero