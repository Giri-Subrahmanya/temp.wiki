To understand the concept of limits for multivariable functions, let us have a look at the limits of functions of one variable.

## OPEN INTERVAL
An open interval about "c" is given by $(d-\delta,c+\delta)$, where $\delta$ is some real number.

An open interval about $5$ for $\delta = 2$ is $(3,7)$.

<img src="https://github.com/user-attachments/assets/c69a067a-5024-429f-814e-d9b1b80702e5" width="650" alt="image" >


## **INFORMAL DESCTRIPTION**
A function $f(x)$ is defined on an open interval about $c$, except possibly at $c$. If the value of $f(x)$ is sufficiently close to $L$ for all $x$ _**sufficiently**_ close to $c$, then we say that $f$ approaches **limit** $L$ as $x$ approaches $c$. It is given as follows:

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

These two observations will help us to informally describe "Left Limit" and "Right Limit".

## LEFT LIMIT

A function $f(x)$ is defined on an open interval about $c$, except possibly at $c$. If the value of $f(x)$ is sufficiently close to $L$ for all $x<c$ _**sufficiently**_ close to $c$, then we say that the left limit of $f$ exists at $c$ and is equal to $L$. It is given as:

$$\lim_{x\rightarrow c^-}f(x)=L$$

## RIGHT LIMIT

A function $f(x)$ is defined on an open interval about $c$, except possibly at $c$. If the value of $f(x)$ is sufficiently close to $L$ for all $x>c$ _**sufficiently**_ close to $c$, then we say that the right limit of $f$ exists at $c$ and is equal to $L$. It is given as:

$$\lim_{x\rightarrow c^+}f(x)=L$$

## LIMIT

A function $f(x)$ is defined on an open interval about $c$, except possibly at $c$. We say that the limit of $f(x)$ at $c$ exists and is equal to $L$ if $:$
* Left hand limit of $f$ exists at $c$ and is equal to $L$
* Right hand limit of $f$ exists at $c$ and is equal to $L$

## ADDITIONAL MENTION

As mentioned in the introductory page, these notes are aimed at providing an intuition about the concepts. To formally understand what "**_sufficiently close_** " means, kindly have a look at the _**EPSILON-DELTA**_ definition of limit.