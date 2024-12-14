## Creating a Main Class

Creating a Main class defines a start to your new game. Inside the main method create a new instance of a class that extends 'Game'
```
public class Main {
	public static void main(String[] args) {
		TestingGame game = new TestingGame("Game", 1280, 740);
		game.start();
	}
}
```

Class that extends Game:

```
public class TestingGame extends Game {

	private static final long serialVersionUID = 1L;

	public TestingGame(String title, int width, int height) {
		super(title, width, height);
	}
	
	public void update(double deltaTime) {
		// Called each frame
	}

	@Override
	public List<Render> addRender() {
		List<Render> renders = new ArrayList<>();
		return renders; // Upon rendering, renders is sorted by layer and its Consumer<Graphics> is then rendered in order by layer
	}
	
}

```

## Rendering your first object

Inside addRender() you can add a Render object for rendering

A Render object holds an integer value for layer (Higher the value the further away from the camera)

Rendering a blue rectangle at 100, 100 the size of 500, 500:

```
@Override
public List<Render> addRender() {
	List<Render> renders = new ArrayList<>();
		
	renders.add(new Render(1, g -> {
		g.setColor(Color.blue);
		g.fillRect(100, 100, 500, 500);
	}));
	
	return renders;
}
```