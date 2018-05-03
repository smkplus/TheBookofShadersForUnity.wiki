
![Image](https://thebookofshaders.com/07/froebel.jpg)

Alice Hubbard, Providence, United States, ca. 1892. Photo: Zindman/Freemont.
Shapes

Finally! We have been building skills for this moment! You have learned most of the GLSL foundations, types and functions. You have practiced your shaping equations over and over. Now is the time to put it all together. You are up for this challenge! In this chapter you'll learn how to draw simple shapes in a parallel procedural way.
Rectangle

Imagine we have grid paper like we used in math classes and our homework is to draw a square. The paper size is 10x10 and the square is supposed to be 8x8. What will you do?
![grid](https://thebookofshaders.com/07/grid_paper.jpg)

You'd paint everything except the first and last rows and the first and last column, right?

How does this relate to shaders? Each little square of our grid paper is a thread (a pixel). Each little square knows its position, like the coordinates of a chess board. In previous chapters we mapped x and y to the red and green color channels, and we learned how to use the narrow two dimensional territory between 0.0 and 1.0. How can we use this to draw a centered square in the middle of our billboard?

Let's start by sketching pseudocode that uses if statements over the spatial field. The principles to do this are remarkably similar to how we think of the grid paper scenario.

```c
if ( (X GREATER THAN 1) AND (Y GREATER THAN 1) )
    paint white
else
    paint black
```

Now that we have a better idea of how this will work, let’s replace the if statement with step(), and instead of using 10x10 let’s use normalized values between 0.0 and 1.0:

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

The step() function will turn every pixel below 0.1 to black (vec3(0.0)) and the rest to white (vec3(1.0)) . The multiplication between left and bottom works as a logical AND operation, where both must be 1.0 to return 1.0 . This draws two black lines, one on the bottom and the other on the left side of the canvas.


![rect](https://thebookofshaders.com/07/rect-01.jpg)

In the previous code we repeat the structure for each axis (left and bottom). We can save some lines of code by passing two values directly to step() instead of one. That looks like this:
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

circle by length
![circle by length](https://user-images.githubusercontent.com/16706911/39587511-f3f489be-4f0e-11e8-8d87-93929e7de960.PNG)
circle by distance
![circle by distance](https://user-images.githubusercontent.com/16706911/39587509-f37611c4-4f0e-11e8-82c4-8a13b5afa8c8.PNG)


