For a lot of things, you will probably need more control over your effeks.

To do this, you need an Dynamic Input and an expression.

![Dynamic Inputs](https://cdn.discordapp.com/attachments/732731816250834965/840329495121887352/unknown.png)

Here's a simple expression to rotate the effek based off dynamic inputs.
```java
@O.x = @In0
@O.y = @In1
@O.z = @In2
```

![Touhou "remilia_heart_bullet" example](https://cdn.discordapp.com/attachments/732731816250834965/840328889477103666/unknown.png)

![Source effek](https://effekseer.github.io/images/contributes/TouhouStrategy/03.gif)
[Here's where you can find the above effek](https://effekseer.github.io/en/contributes/TouhouStrategy/index.html)

In the effek above, Controller has its rotation set to `"ParamaterType Fixed"`, and the `"Ex."` or "Expression" set to the Rotation expression

![Adding the expression to the rotation](https://cdn.discordapp.com/attachments/722268706712846418/840330473351806996/unknown.png)

Mover just moves on a linear path at a speed of 1 on the z axis

```java
		Effek effek = Effeks.get("test:bullet");
		if (effek != null) {
			EffekEmitter emitter = effek.getOrCreate("test:test");
			emitter.setPosition(
					Minecraft.getInstance().player.getPosX(),
					Minecraft.getInstance().player.getPosY(),
					Minecraft.getInstance().player.getPosZ()
			);
			emitter.setPaused(false);
			emitter.setDynamicInput(0, (float)Math.toRadians(Minecraft.getInstance().player.rotationPitch));
			emitter.setDynamicInput(1, (float)Math.toRadians(-Minecraft.getInstance().player.rotationYaw));
			emitter.setDynamicInput(2, 0);
		}
	}
```

Here's some sample code to make the effek rotate based off the direction the player's looking