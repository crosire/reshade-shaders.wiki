Note: A lot of this is taken from [The Minecraft Shaders wiki](https://shaders.fandom.com/wiki/Shader_Optimization)

### Implementation of Built-in Functions

a / b == a * rcp(b)

1./a == rcp(a)

sqrt(a) == a * rsqrt(a)

pow(a, b) == exp2(log2(a) * b)

exp(a) == exp2(a * constant)

normalize(a) == a * rsqrt(dot(a,a))

lerp(a, b, c) == (b-a) * c + a 

### Tricks
if (abs(a) == -abs(b)) //Single instruction compare. True if both values are 0

x = smoothstep(0.0,1.0,x); //smoothstep
x = x*x*(3.0 - 2.0*x); //faster smoothstep alternative (only works in the 0 to 1 range though)


### Identities

pow((a+b),2.) == (a+b) * (a+b) == a*a + 2.*a*b + b*b == a*a + a*b + a*b + b*b == dot(float4(a,a,a,b),float4(a,b,b,b))

pow((a-b),2.) == (a-b) * (a-b) == a*a – 2.*a*b + b*b == a*a - a*b - a*b + b*b == dot(float4(a,-a,-a,b),float4(a,b,b,b))

pow(x,1.5) == x = x * x * rsqrt(x)

exp(a+b) == exp(a) * exp(b)

pow(pow(a,b),c) == pow(a, b*c)

a / pow(b, c) == a * pow(b,-c)

log(a) + log(b) == log(a*b)

log(a/b) == log(a) - log(b)

log(pow(a,b)) == b * log(a)

log(sqrt(a)) == log(a) * 0.5

cross(a, cross(b, c)) = b * dot(a,c) - c * dot(a,b) 

