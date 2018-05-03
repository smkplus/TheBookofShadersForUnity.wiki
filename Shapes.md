![Alice Hubbard, Providence, United States, ca. 1892. Photo: Zindman/Freemont.](https://thebookofshaders.com/07/froebel.jpg)

## Shapes

Finally! We have been building skills for this moment! You have learned most of the GLSL foundations, types and functions. You have practiced your shaping equations over and over. Now is the time to put it all together. You are up for this challenge! In this chapter you'll learn how to draw simple shapes in a parallel procedural way.

### Rectangle

Imagine we have grid paper like we used in math classes and our homework is to draw a square. The paper size is 10x10 and the square is supposed to be 8x8. What will you do?

![](https://thebookofshaders.com/07/grid_paper.jpg)

You'd paint everything except the first and last rows and the first and last column, right?

How does this relate to shaders? Each little square of our grid paper is a thread (a pixel). Each little square knows its position, like the coordinates of a chess board. In previous chapters we mapped *x* and *y* to the *red* and *green* color channels, and we learned how to use the narrow two dimensional territory between 0.0 and 1.0. How can we use this to draw a centered square in the middle of our billboard?

Let's start by sketching pseudocode that uses `if` statements over the spatial field. The principles to do this are remarkably similar to how we think of the grid paper scenario.

```glsl
if ( (X GREATER THAN 1) AND (Y GREATER THAN 1) )
    paint white
else
    paint black
```

Now that we have a better idea of how this will work, let’s replace the `if` statement with [`step()`](../glossary/?search=step), and instead of using 10x10 let’s use normalized values between 0.0 and 1.0:

```hlsl
Shader "TheBookOfShaders/Rectangle"
{
	Properties
	{
		_Left("Left",Range(0,1)) = 0.1
		_Bottom("Bottom",Range(0,1)) = 0.1
	}
	SubShader
	{

		Pass
		{
			CGPROGRAM
			#pragma vertex vert
			#pragma fragment frag
			
			#include "UnityCG.cginc"

			struct appdata
			{
				float4 vertex : POSITION;
				float2 uv : TEXCOORD0;
			};

			struct v2f
			{
				float2 uv : TEXCOORD0;
				float4 vertex : SV_POSITION;
			};

			v2f vert (appdata v)
			{
				v2f o;
				o.vertex = UnityObjectToClipPos(v.vertex);
				o.uv = v.uv;
				return o;
			}

			float _Left,_Bottom;
			
			fixed4 frag (v2f i) : SV_Target
			{
				float2 uv = i.uv;
				float3 color = float3(1,1,1);

				// Each result will return 1.0 (white) or 0.0 (black).
				float left = step(_Left,uv.x);   // Similar to ( X greater than _Left )
				float bottom = step(_Bottom,uv.y); // Similar to ( Y greater than _Bottom )

				// The multiplication of left*bottom will be similar to the logical AND.
				float result = left * bottom;
				color *= result;

				return float4(color,1.0);
			}
			ENDCG
		}
	}
}
```

The [`step()`](../glossary/?search=step) function will turn every pixel below 0.1 to black (`float3(0,0,0)`) and the rest to white (`float3(1,1,1)`) . The multiplication between `left` and `bottom` works as a logical `AND` operation, where both must be 1.0 to return 1.0 . This draws two black lines, one on the bottom and the other on the left side of the canvas.

![](https://thebookofshaders.com/07/rect-01.jpg)

In the previous code we repeat the structure for each axis (left and bottom). We can save some lines of code by passing two values directly to [`step()`](../glossary/?search=step) instead of one. That looks like this:

```glsl
float2 borders = step(0.1,st);
float pct = borders.x * borders.y;
```

So far, we’ve only drawn two borders (bottom-left) of our rectangle. Let's do the other two (top-right). Check out the following code:

<div class="codeAndCanvas" data="rect-making.frag"></div>

Uncomment *lines 21-22* and see how we invert the `st` coordinates and repeat the same [`step()`](../glossary/?search=step) function. That way the `float2(0.0,0.0)` will be in the top right corner. This is the digital equivalent of flipping the page and repeating the previous procedure.

![](https://thebookofshaders.com/07/rect-02.jpg)

Take note that in *lines 18 and 22* all of the sides are being multiplied together. This is equivalent to writing:

```hlsl
    // bottom-left
    float2 bl = step(float2(_Left,_Bottom),uv);
    float pct = bl.x * bl.y;

    // top-right
    float2 tr = step(float2(_Right,_Top),1.0-uv);
    pct *= tr.x * tr.y;
```

So far, we’ve only drawn two borders (bottom-left) of our rectangle. Let's do the other two (top-right). Check out the following code:

```hlsl
// Author @patriciogv - 2015
// Converted By SeyedMortezaKamali - 2017
// http://patriciogonzalezvivo.com

Shader "TheBookOfShaders/Rectangle"
{
	Properties
	{
		_Left("Left",Range(0,1)) = 0.1
		_Bottom("Bottom",Range(0,1)) = 0.1
		_Top("Top",Range(0,1)) = 0.1
		_Right("Right",Range(0,1)) = 0.1
	}
	SubShader
	{
	Pass
	{
	CGPROGRAM
	#pragma vertex vert
	#pragma fragment frag
			
	#include "UnityCG.cginc"

	struct appdata
	{
	float4 vertex : POSITION;
	float2 uv : TEXCOORD0;
	};

	struct v2f
	{
	float2 uv : TEXCOORD0;
	float4 vertex : SV_POSITION;
	};

	v2f vert (appdata v)
	{
	v2f o;
	o.vertex = UnityObjectToClipPos(v.vertex);
	o.uv = v.uv;
	return o;
	}

	float _Left,_Bottom,_Top,_Right;
			
	fixed4 frag (v2f i) : SV_Target
			
    {
    float2 uv = i.uv;
    float3 color = float3(1,1,1);


    // bottom-left
    float2 bl = step(float2(_Left,_Bottom),uv);
    float pct = bl.x * bl.y;

    // top-right
    float2 tr = step(float2(_Right,_Top),1.0-uv);
    pct *= tr.x * tr.y;

    color *= pct;

    return float4(color,1.0);

    }
    ENDCG
    }
  }
}
```

![rectangle](https://user-images.githubusercontent.com/16706911/39587513-f4653eca-4f0e-11e8-9590-8727fe59d8f6.PNG)

Interesting right? This technique is all about using [`step()`](../glossary/?search=step) and multiplication for logical operations and flipping the coordinates.

Before going forward, try the following exercises:

* Change the size and proportions of the rectangle.

* Experiment with the same code but using [`smoothstep()`](../glossary/?search=smoothstep) instead of [`step()`](../glossary/?search=step). Note that by changing values, you can go from blurred edges to elegant smooth borders.

* Do another implementation that uses [`floor()`](../glossary/?search=floor).

* Choose the implementation you like the most and make a function of it that you can reuse in the future. Make your function flexible and efficient.

* Make another function that just draws the outline of a rectangle.

* How do you think you can move and place different rectangles in the same billboard? If you figure out how, show off your skills by making a composition of rectangles and colors that resembles a [Piet Mondrian](http://en.wikipedia.org/wiki/Piet_Mondrian) painting.

![Piet Mondrian - Tableau (1921)](https://thebookofshaders.com/07/mondrian.jpg)




### Circles

It's easy to draw squares on grid paper and rectangles on cartesian coordinates, but circles require another approach, especially since we need a "per-pixel" algorithm. One solution is to *re-map* the spatial coordinates so that we can use a [`step()`](../glossary/?search=step) function to draw a circle.

How? Let's start by going back to math class and the grid paper, where we opened a compass to the radius of a circle, pressed one of the compass points at the center of the circle and then traced the edge of the circle with a simple spin.

![](https://thebookofshaders.com/07/compass.jpg)

Translating this to a shader where each square on the grid paper is a pixel implies *asking* each pixel (or thread) if it is inside the area of the circle. We do this by computing the distance from the pixel to the center of the circle.

![](https://thebookofshaders.com/07/circle.jpg)

There are several ways to calculate that distance. The easiest one uses the [`distance()`](../glossary/?search=distance) function, which internally computes the [`length()`](../glossary/?search=length) of the difference between two points (in our case the pixel coordinate and the center of the canvas). The `length()` function is nothing but a shortcut of the [hypotenuse equation](http://en.wikipedia.org/wiki/Hypotenuse) that uses square root ([`sqrt()`](../glossary/?search=sqrt)) internally.

![](https://thebookofshaders.com/07/hypotenuse.png)

You can use [`distance()`](../glossary/?search=distance), [`length()`](../glossary/?search=length) or [`sqrt()`](../glossary/?search=sqrt) to calculate the distance to the center of the billboard. The following code contains these three functions and the non-surprising fact that each one returns exactly same result.

* Comment and uncomment lines to try the different ways to get the same result.

```hlsl
Shader "TheBookOfShaders/Circle"
{
	Properties
	{
		_Position("Position",Vector) = (0.5,0.5,0,0) // center = (0.5,0.5)
	}
	SubShader
	{

		Pass
		{
			CGPROGRAM
			#pragma vertex vert
			#pragma fragment frag
			
			#include "UnityCG.cginc"

			struct appdata
			{
				float4 vertex : POSITION;
				float2 uv : TEXCOORD0;
			};

			struct v2f
			{
				float2 uv : TEXCOORD0;
				float4 vertex : SV_POSITION;
			};

			v2f vert (appdata v)
			{
				v2f o;
				o.vertex = UnityObjectToClipPos(v.vertex);
				o.uv = v.uv;
				return o;
			}

			float _Radius;
			float4 _Position;
			
			fixed4 frag (v2f i) : SV_Target
			{
			float2 st = i.uv;
				float pct = 0.0;

				// a. The DISTANCE from the pixel to the center
				pct = distance(st,_Position.xy);

				// b. The LENGTH of the floattor
				//    from the pixel to the center
				// float2 toCenter = _Position-st;
				// pct = length(toCenter);

				// c. The SQUARE ROOT of the floattor
				//    from the pixel to the center
				// float2 tC = _Position-st;
				// pct = sqrt(tC.x*tC.x+tC.y*tC.y);

				float3 color = float3(1,1,1)*pct;

				return float4( color, 1.0 );
			}
			ENDCG
		}
	}
}
```

![circle by distance](https://user-images.githubusercontent.com/16706911/39593964-9a19fc78-4f20-11e8-9dbe-c6678fcae38f.PNG)
![circle by length](https://user-images.githubusercontent.com/16706911/39593965-9a490432-4f20-11e8-8d3e-7d75327b2496.PNG)


<div class="codeAndCanvas" data="circle-making.frag"></div>

In the previous example we map the distance to the center of the billboard to the color brightness of the pixel. The closer a pixel is to the center, the lower (darker) value it has. Notice that the values don't get too high because from the center ( `float2(0.5, 0.5)` ) the maximum distance barely goes over 0.5. Contemplate this map and think:

* What you can infer from it?

* How we can use this to draw a circle?

* Modify the above code in order to contain the entire circular gradient inside the canvas.

### Distance field

We can also think of the above example as an altitude map, where darker implies taller. The gradient shows us something similar to the pattern made by a cone. Imagine yourself on the top of that cone. The horizontal distance to the edge of the cone is 0.5. This will be constant in all directions. By choosing where to “cut” the cone you will get a bigger or smaller circular surface.

![](https://thebookofshaders.com/07/distance-field.jpg)

Basically we are using a re-interpretation of the space (based on the distance to the center) to make shapes. This technique is known as a “distance field” and is used in different ways from font outlines to 3D graphics.

Try the following exercises:

* Use [`step()`](../glossary/?search=step) to turn everything above 0.5 to white and everything below to 0.0.

* Inverse the colors of the background and foreground.

* Using [`smoothstep()`](../glossary/?search=smoothstep), experiment with different values to get nice smooth borders on your circle.

* Once you are happy with an implementation, make a function of it that you can reuse in the future.

* Add color to the circle.

* Can you animate your circle to grow and shrink, simulating a beating heart? (You can get some inspiration from the animation in the previous chapter.)

* What about moving this circle? Can you move it and place different circles in a single billboard?

* What happens if you combine distances fields together using different functions and operations?

```glsl
pct = distance(st,float2(0.4)) + distance(st,float2(0.6));
pct = distance(st,float2(0.4)) * distance(st,float2(0.6));
pct = min(distance(st,float2(0.4)),distance(st,float2(0.6)));
pct = max(distance(st,float2(0.4)),distance(st,float2(0.6)));
pct = pow(distance(st,float2(0.4)),distance(st,float2(0.6)));
```

* Make three compositions using this technique. If they are animated, even better!

#### For your tool box

In terms of computational power the [`sqrt()`](../glossary/?search=sqrt) function - and all the functions that depend on it - can be expensive. Here is another way to create a circular distance field by using [`dot()`](../glossary/?search=dot) product.

<div class="codeAndCanvas" data="circle.frag"></div>

### Useful properties of a Distance Field

![Zen garden](https://thebookofshaders.com/07/zen-garden.jpg)

Distance fields can be used to draw almost everything. Obviously the more complex a shape is, the more complicated its equation will be, but once you have the formula to make distance fields of a particular shape it is very easy to combine and/or apply effects to it, like smooth edges and multiple outlines. Because of this, distance fields are popular in font rendering, like [Mapbox GL Labels](https://www.mapbox.com/blog/text-signed-distance-fields/), [Matt DesLauriers](https://twitter.com/mattdesl) [Material Design Fonts](http://mattdesl.svbtle.com/material-design-on-the-gpu) and [as is describe on Chapter 7 of iPhone 3D Programming, O’Reilly](http://chimera.labs.oreilly.com/books/1234000001814/ch07.html#ch07_id36000921).

Take a look at the following code.
```hlsl
Shader "TheBookOfShaders/ZenGarden"
{
	SubShader
	{

		Pass
		{
			CGPROGRAM
			#pragma vertex vert
			#pragma fragment frag
			
			#include "UnityCG.cginc"

			struct appdata
			{
				float4 vertex : POSITION;
				float2 uv : TEXCOORD0;
			};

			struct v2f
			{
				float2 uv : TEXCOORD0;
				float4 vertex : SV_POSITION;
			};

			v2f vert (appdata v)
			{
				v2f o;
				o.vertex = UnityObjectToClipPos(v.vertex);
				o.uv = v.uv;
				return o;
			}

			
			fixed4 frag (v2f i) : SV_Target
			{
			float2 st = i.uv;
			float3 color = float3(0,0,0);
			float d = 0.0;

			// Remap the space to -1. to 1.
			st = st *2.-1.;

			// Make the distance field
			d = length( abs(st)-.3 );
			// d = length( min(abs(st)-.3,0.) );
			// d = length( max(abs(st)-.3,0.) );

			// Visualize the distance field
			return float4(float3(1,1,1)*frac(d*10.0),1.0);

			// Drawing with the distance field
			// return float4(float3(1,1,1)*step(.3,d),1.0);
			// return float4(float3(1,1,1)* (step(.3,d) * step(d,.4)),1.0);
			// return float4(float3(1,1,1)*(smoothstep(.3,.4,d)* smoothstep(.6,.5,d)) ,1.0);
			}
			ENDCG
		}
	}
}
```

<div class="codeAndCanvas" data="rect-df.frag"></div>

We start by moving the coordinate system to the center and shrinking it in half in order to remap the position values between -1 and 1. Also on *line 24* we are visualizing the distance field values using a [`fract()`](../glossary/?search=fract) function making it easy to see the pattern they create. The distance field pattern repeats over and over like rings in a Zen garden.

Let’s take a look at the distance field formula on *line 19*. There we are calculating the distance to the position on `(.3,.3)` or `float3(.3,.3,.3)` in all four quadrants (that’s what [`abs()`](../glossary/?search=abs) is doing there).

If you uncomment *line 20*, you will note that we are combining the distances to these four points using the [`min()`](../glossary/?search=min) to zero. The result produces an interesting new pattern.

Now try uncommenting *line 21*; we are doing the same but using the [`max()`](../glossary/?search=max) function. The result is a rectangle with rounded corners. Note how the rings of the distance field get smoother the further away they get from the center.

Finish uncommenting *lines 27 to 29* one by one to understand the different uses of a distance field pattern.

### Polar shapes

![Robert Mangold - Untitled (2008)](https://thebookofshaders.com/07/mangold.jpg)

In the chapter about color we map the cartesian coordinates to polar coordinates by calculating the *radius* and *angles* of each pixel with the following formula:

```glsl
float2 pos = float2(0.5,0.5)-st;
float r = length(pos)*2.0;
float a = atan2(pos.x,pos.y);
```

We use part of this formula at the beginning of the chapter to draw a circle. We calculated the distance to the center using [`length()`](../glossary/?search=length). Now that we know about distance fields we can learn another way of drawing shapes using polar coordinates.

This technique is a little restrictive but very simple. It consists of changing the radius of a circle depending on the angle to achieve different shapes. How does the modulation work? Yes, using shaping functions!

Below you will find the same functions in the cartesian graph and in a polar coordinates shader example (between *lines 21 and 25*). Uncomment the functions one-by-one, paying attention the relationship between one coordinate system and the other.

<div class="simpleFunction" data="y = cos(x*3.);
//y = abs(cos(x*3.));
//y = abs(cos(x*2.5))*0.5+0.3;
//y = abs(cos(x*12.)*sin(x*3.))*.8+.1;
//y = smoothstep(-.5,1., cos(x*10.))*0.2+0.5;"></div>

<div class="codeAndCanvas" data="polar.frag"></div>

```hlsl
Shader "TheBookOfShaders/PolarShape"
{
	Properties
	{
		_PolygonNumber("PolygonNumber",Range(3,15)) = 3
		_Position("Position",Vector) = (0.5,0.5,0,0) // center = (0.5,0.5)
	}
	SubShader
	{

		Pass
		{
			CGPROGRAM
			#pragma vertex vert
			#pragma fragment frag
			
			#include "UnityCG.cginc"

			struct appdata
			{
				float4 vertex : POSITION;
				float2 uv : TEXCOORD0;
			};

			struct v2f
			{
				float2 uv : TEXCOORD0;
				float4 vertex : SV_POSITION;
			};

			v2f vert (appdata v)
			{
				v2f o;
				o.vertex = UnityObjectToClipPos(v.vertex);
				o.uv = v.uv;
				return o;
			}

			float4 _Position;
			int _PolygonNumber;
			
			fixed4 frag (v2f i) : SV_Target
			{
			float2 st = i.uv;
			float3 color = float3(0,0,0);

			float2 pos = _Position-st;

			float r = length(pos)*2.0;
			float a = atan2(pos.x,pos.y);

			float f = cos(a*_PolygonNumber);
			// f = abs(cos(a*_PolygonNumber));
			// f = abs(cos(a*2.5))*.5+0.3;
			// f = abs(cos(a*12.)*sin(a*_PolygonNumber))*.8+.1;
			// f = smoothstep(-.5,1., cos(a*10.))*0.2+0.5;

			color = float3(1,1,1)*smoothstep(f+0.02,f,r);

			return float4( color, 1.0 );
			}
			ENDCG
		}
	}
}
```

Try to:

* Animate these shapes.
* Combine different shaping functions to *cut holes* in the shape to make flowers, snowflakes and gears.
* Use the `plot()` function we were using in the *Shaping Functions Chapter* to draw just the contour.

### Combining powers

Now that we've learned how to modulate the radius of a circle according to the angle using the [`atan()`](../glossary/?search=atan) to draw different shapes, we can learn how use `atan()` with distance fields and apply all the tricks and effects possible with distance fields.

The trick will use the number of edges of a polygon to construct the distance field using polar coordinates. Check out [the following code](http://thndl.com/square-shaped-shaders.html) from [Andrew Baldwin](https://twitter.com/baldand).

```hlsl
Shader "TheBookOfShaders/Polygon"
{
	Properties{
		_PolygonNumber("PolygonNumber",Range(3,15)) = 3
	}
	SubShader
	{

		Pass
		{
			CGPROGRAM
			#pragma vertex vert
			#pragma fragment frag
			
			#include "UnityCG.cginc"

			#define PI 3.14159265359
			#define TWO_PI 6.28318530718

			struct appdata
			{
				float4 vertex : POSITION;
				float2 uv : TEXCOORD0;
			};

			struct v2f
			{
				float2 uv : TEXCOORD0;
				float4 vertex : SV_POSITION;
			};

			v2f vert (appdata v)
			{
				v2f o;
				o.vertex = UnityObjectToClipPos(v.vertex);
				o.uv = v.uv;
				return o;
			}

			// Number of sides of your shape
			int _PolygonNumber = 3;
			
			fixed4 frag (v2f i) : SV_Target
			{
			float2 st = i.uv;
			float3 color = float3(0,0,0);
			float d = 0.0;

			// Remap the space to -1. to 1.
			st = st *2.-1.;


			// Angle and radius from the current pixel
			float a = atan2(st.y,st.x)+PI;
			float r = TWO_PI/float(_PolygonNumber);

			// Shaping function that modulate the distance
			d = cos(floor(.5+a/r)*r-a)*length(st);

			color = float3(1,1,1)*smoothstep(.41,.4,d);
			//color = float3(1,1,1)*d;

			return float4(color,1.0);
			}
			ENDCG
		}
	}
}
```

<div class="codeAndCanvas" data="shapes.frag"></div>

* Using this example, make a function that inputs the position and number of corners of a desired shape and returns a distance field value.

* Mix distance fields together using [`min()`](../glossary/?search=min) and [`max()`](../glossary/?search=max).

* Choose a geometric logo to replicate using distance fields.

Congratulations! You have made it through the rough part! Take a break and let these concepts settle - drawing simple shapes in Processing is easy but not here. In shader-land drawing shapes is twisted, and it can be exhausting to adapt to this new paradigm of coding.

Now that you know how to draw shapes I'm sure new ideas will pop into your mind. In the following chapter you will learn how to move, rotate and scale shapes. This will allow you to make compositions!
