# Entry 2: Learning my tool - Godot

##### 12/14/26

### How have I been learning my tool?

---

Godot is my definite tool as of now, and I will continue learning Godot. For the past few weeks since my last blog, I've done lessons 6-18 using [GDScript guide](https://gdquest.github.io), which prominently includes concepts like delta, loops, vectors, and arrays.

The example below is a good example of the use of `delta`:

```godot
func _process(delta):
	rotate(0.05)
	move_local_x(5)
```

`_process()` is a built-in Godot function that does calculations or continuous actions, with the other two functions, `rotate()` and `move_local_x()` are man-made functions that'll be run continously.

Essentially `delta` is really just a time difference that varies each frame measured in seconds, ensuring consistent performance for everyone. It allows for time-dependent over frame-dependent functions.

In this case, we use delta to ensure smooth movement when rotating our subject 0.05 radians and moving our subject 5 pixels per frame, given the meaning of `delta`.

img
2D vectors are a common value type, such as `Vector2` which uses a constructor function call—taking in a decimal for the x-coordinate and for the y-coordinate. It's utilized for smooth movement and precision.

In the instance below, we can see that we can use `Vector2` to change the scale of our subject.

```godot
func level_up():
	level += 1
	max_health *= 1.1
	scale += Vector2(0.2,0.2)
```

img

### Engineering Design Process

---

I've passed stage 1 of the engineering design process, which was to define the problem, so now I'm currently on stage 2: to continue researching my problem. Over the course of the next week and over the break, I plan to continue learning my tool, Godot. Although I aim to finish the lessons on the website I was using to learn Godot ([GDScript guide](https://gdquest.github.io)), I'd still like to do some extra research on the side so I can further deepen my understanding of Godot before I actually apply it to my project. The past couple of weeks I was able to comprehend the mere basics of Godot with the first few lessons I did, so I'd like to wrap up and move on to some potentially more complex concepts.

### Skills

---

Below are the skills I've learned while working on my blog.

- text
    - text
- text
    - text

### Next Steps

For my next steps, I plan to attempt to finish every lesson on [GDScript guide](https://gdquest.github.io/learn-gdscript/) (up to lesson 27) so that I could possibly start tinkering with my tool on my actual project. So, I'm going to continue strengthening my knowledge on my tool/problem as I tinker and explore further.

[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
