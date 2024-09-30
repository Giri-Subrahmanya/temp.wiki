# APPROACH A POINT ALONG DIFFERENT CURVES

Sometimes, substitution might not be possible. At the same time, there wouldn't be any common factors between the numerator and the denominator. 

In such a situation, what we can do is

* Approach the point through different curves.
* The curve should pass through the point

>This is generally used to show that the limit does not exist.

If we wish to find $\displaystyle \lim\limits _{( x,y)\rightarrow ( 0,0)} f( x,y)$, we could use $\displaystyle y=mx$ or $\displaystyle y=mx^{2}$. We could use other curves also. However, these are the most commonly used curves.

If we wish to find $\displaystyle \lim _{( x,y)\rightarrow ( 5,3)} f( x,y)$, we could probably use $\displaystyle y=\frac{3}{5} x$ or $\displaystyle y=\frac{3}{25} x^{2}$. 

>The curve must pass through the point at which we need to find the limit.


$$\boxed{\begin{matrix}
\mathbf{If\ we\ get\ different\ limits\ along\ different\ curves,\ we\ can\ say\ that\ the\ limit\ does\ not\ exist\ at\ that\ point.}
\end{matrix}
}$$

#### Note :- if we get the same limit at a point along different curves, still it would not be enough to say that the limit exists at that point. We will see what we can do in such cases.

### Example

$\displaystyle f( x,y) =\frac{3xy}{x^{2} +y^{2}}$. $\mathrm{Find} \displaystyle \lim _{( x,y)\rightarrow ( 0,0)} f( x,y) \mathrm{\ if\ it\ exists.}$

Here, substitution is clearly not possible. There are no common factors ibetween the numerator and the denominator.

Let us approach $\displaystyle ( 0,0)$ along $\displaystyle y=mx$.

$$f( x,y)\Bigl|_{y=mx} =\frac{3x( mx)}{x^{2} +( mx)^{2}} =\frac{3mx^{2}}{x^{2} +m^{2} x^{2}} =\frac{3mx^{2}}{\left( 1+m^{2}\right) x^{2}} =\frac{3m}{1+m^{2}}$$

Now, let us find $\lim\limits_{( x,y)\rightarrow ( 0,0)} f( x,y)\Bigl|_{y=mx}$

$$ \begin{matrix} 
\lim\limits_{(x,y)\rightarrow (0,0)} f(x,y) |_{y=mx} & =& \lim\limits_{(x,y)\rightarrow (0,0)} \frac{3m}{1+m^2} \\
& & \\
& = & \frac{3m}{1+m^2}
\end{matrix} $$