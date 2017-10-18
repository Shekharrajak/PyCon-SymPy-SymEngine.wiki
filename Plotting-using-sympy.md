```

# some loading of the sympy module and initial declaration of some
# symbols

import sympy as sp
x, y, z, t = sp.symbols('x y z t')
f, g, h = sp.symbols('f g h', cls=sp.Function)

# define an expression
f=sp.exp(-x)*x**2/(1-sp.log(x))

#look at integral of f
sp.pprint(sp.Integral(f))

#plot it
sp.plotting.plot(f, (x,0.5,1))

#evaluate it
f.subs(x,0.7)

# In order to work with the function f numerically 
# create a python function, e.g. a lambda function
ff=lambda x: x**2*exp(-x)/(-log(x) + 1)
# evaluate
ff(0.7)

# instead of copy and paste we can create a python lambda function 
# directly from the sympy function
lam_f=sp.utilities.lambdify(x,f(x))
# and evaluate
lam_f(0.7)

# another way to do a python function, for longer things
def fff(xx):
    return f.subs(x,xx)
fff(0.7)

# evaluate for a vector and randomize to pretend this 
# is a measurement (the vectorize method is provided by
# the numpy package which is automatically loaded directly
# into the interactive name space in an ipython --pylab session
xx = linspace(0.5,1,18)
yy = vectorize(fff)(xx)
# or
yy = vectorize(lam_f)(xx)
r  = 0.1
yy = yy * (1. + r*(2.*rand(len(yy))-1))

plot(xx,yy,'o')
savefig('plot_sympy_function.png')



```