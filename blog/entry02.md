# Entry 2: Learning my tool - Godot

##### 12/14/26

### How have I been learning my tool?

---

Godot is my definite tool as of now, and I will continue learning Godot. For the past few weeks since my last blog, I've done lessons 6-18 using [GDScript guide](https://gdquest.github.io), which prominently includes concepts like delta, vectors, loops, and arrays.

The example below is a good example of the use of `delta`:

```godot
func _process(delta):
	rotate(0.05)
	move_local_x(5)
```

`_process()` is a built-in Godot function that does calculations or continuous actions, with the other two functions, `rotate()` and `move_local_x()` being man-made functions that'll be run continuously.

Essentially `delta` is really just a time difference that varies each frame, measured in seconds, ensuring consistent performance for everyone. It allows for time-dependent over frame-dependent functions.

In this case, we use delta to ensure smooth movement when rotating our subject 0.05 radians and moving our subject 5 pixels EVERY frame, given the meaning of `delta`.

<img width="800" height="450" alt="2026-12-1916-04-36-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/92275fea-beb6-42c5-82a4-568bbae5665d" />

2D vectors are a common value type, such as `Vector2` which uses a constructor function call—taking in a decimal for the x-coordinate and for the y-coordinate. It's utilized for smooth movement and precision.

In the instance below, we can see that we can use `Vector2` to change the scale of our subject.

```godot
func level_up():
	level += 1
	max_health *= 1.1
	scale += Vector2(0.2,0.2)
```

<img width="800" height="450" alt="2026-12-1916-05-51-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/965c8b3a-5a83-4f6d-a72b-cdfe29abe3b5" />

Loops are also useful in Godot, being similar to loops in other coding languages such as Java or Javascript. For example, `while` and `for` loops function similarly, with both of them being interchangeable depending on the situation. These same loops can additionally be used to refactor reoccuring code.

Take this code for instance:

```godot
func run():
	jump(200, 0)
	draw_rectangle(100, 100)

	jump(200, 0)
	draw_rectangle(100, 100)

	jump(200, 0)
	draw_rectangle(100, 100)
```

<img width="800" height="450" alt="2026-12-1916-06-59-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/5a96da74-5eaf-4737-bc5b-a2e849ce1a18" />

The `jump()` and `draw_rectangle()` functions would run three times successfully, but the code could easily be refactored and shortened to the following:

```godot
func run():
	for num in range(3):
		jump(200, 0)
		draw_rectangle(100, 100)
```

The `range()` acts as an array, creating a list of numbers (starting at 0) with a length of its parameter. So, if `range()` had a parameter of 3 and was used in a loop like the one above, this means the loop will run 3 times. To the left of the range, there's room for a temporary loop variable, which is required for a `for` loop. The loop above uses the temporary variable `num` within the range of 3.

Arrays in Godot also function similarly to Java or JavaScript, using `[]` bracket syntax and holding multiple values.

For example, the following code sets up a list of vectors our subject, a turtle, can move to.

```godot
var turtle_path = [Vector2(1,0), Vector2(1,1), Vector2(2,1), Vector2(3,1), Vector2(4,1), Vector2(5,1), Vector2(5,2), Vector2(5,3)]
```

<img width="800" height="450" alt="2026-12-1916-08-14-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/862fa166-397e-4abc-8be8-40d142a0d5db" />

### Engineering Design Process

---

I've passed stage 1 of the engineering design process, which was to define the problem, so now I'm currently on stage 2: to continue researching my problem. Over the course of the next week and over the break, I plan to continue learning my tool, Godot. Although I aim to finish the lessons on the website I was using to learn Godot ([GDScript guide](https://gdquest.github.io)), I'd still like to do some extra research on the side so I can further deepen my understanding of Godot before I actually apply it to my project. The past couple of weeks I was able to comprehend the mere basics of Godot with the first few lessons I did, so I'd like to wrap up and move on to some potentially more complex concepts.

### Skills

---

Below are the skills I've learned while working on my blog.

* Time management
	* With other assignments on my plate, there were times I felt it was hard to push myself further to do more lessons at a time on [GDScript guide](https://gdquest.github.io/learn-gdscript/), but I inevitably had to dedicate some time to do way more than one lesson a week. Within the weeks I had the most stress and work to do, I ensured that I would finish at least 3 Godot lessons by Friday or Saturday every week instead of waiting till Sunday. I believe this was an efficient thing to do, as it prevented me from forgetting and procrastinating. Not only my personal deadlines, but by setting a reminder on my phone to remind me every day, I ensured I never forgot to learn my tool.
* Logical reasoning
	* With a prior coding background in other languages like Java or JavaScript, I used logic to deduce that the functionality of many concepts in Godot is very similar to popular coding languages (like the ones I knew). This was prominent with concepts like `for` and `while` loops, which had almost identical functionality or use. For instance, `for` loops would still need temporary variables, `while` loops make use of inequality operators, and both of the loops are interchangeable, with their personal advantages being universally the same.

### Next Steps

For my next steps, I plan to attempt to finish every lesson on [GDScript guide](https://gdquest.github.io/learn-gdscript/) (up to lesson 27) so that I could possibly start tinkering with my tool on my actual project. So, I'm going to continue strengthening my knowledge of my tool/problem as I tinker and explore further.

[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
