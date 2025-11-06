## __init__ function

The init function is called at the beginning of the code. It's purpose is to determine the render mode, the frame skip, and the max steps, as well as initializing useful objects such as the random state, the action and observation spaces, the pygame handles, and the caches the RL algorithm will use.

### render_mode

The render_mode variable in the init function is used as a way to determine whether the gymnasium code should render the game for human monitoring or not. The implementation of this variable from the template code has not been tested yet so the efficacy/implementation cannot yet be evaluated. 

#### Uses:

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