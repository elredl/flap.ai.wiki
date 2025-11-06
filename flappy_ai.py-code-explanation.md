## __init__ function

The init function is called at the beginning of the code. It's purpose is to determine the render mode, the frame skip, and the max steps, as well as initializing useful objects such as the random state, the action and observation spaces, the pygame handles, and the caches the RL algorithm will use.

### render_mode

The render_mode variable in the init function is used as a way to determine whether the gymnasium code should render the game for human monitoring or not. The implementation of this variable from the template code has not been tested yet so the efficacy/implementation cannot yet be evaluated. 

#### Uses:
This piece of code is the only use in the template code where render_mode is referenced. the only thing it changes is whether or not a screen gets rendered for the game or not.

```
        # Initialize/Reset your Pygame game here
        if self.render_mode == "human":
            if not pygame.get_init():
                pygame.init()
            self.screen = pygame.display.set_mode((288, 512))  # replace with your game size
            self.clock = pygame.time.Clock()
        else:
            if not pygame.get_init():
                pygame.init()
            self.clock = pygame.time.Clock()
```

### frame_skip

The frame_skip variable in the init function is used as the determinant of how many frames the RL algorithm should use for every step. I'm guessing this is to make it less resource-intensive (since not every frame is important or even useful for it). Might be interesting to mess around with it to find optimal value.

#### Uses:
It is only used in this code snippet in the step function. A precursory glance at the code suggests a larger number doesn't actually affect performance, since the action and reward is still computed for every frame. Will have to see if that can change.

```
 # Apply action for frame_skip frames
        for _ in range(self.frame_skip):
            self._do_action(action)
            # --- advance game one tick ---
            self._tick_game()

            # Reward for pipe passes; compute delta if game tracks score
            new_score = self._get_score()
            if new_score > self.score:
                reward += (new_score - self.score) * 1.0
                self.score = new_score

            # Small living reward (optional)
            reward += 0.01

            if self._is_dead():
                reward -= 1.0
                terminated = True
                break
```

### max_steps

This is the most self-explanatory variable of the three. It's just how many steps the RL algorithm goes through before it considers itself successful. It is not used anywhere in the code directly, so the implementation is either left to us or internally by the gymnasium library.