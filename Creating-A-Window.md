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
		
	}

	@Override
	public List<Render> addRender() {
		List<Render> renders = new ArrayList<>();
		return renders;
	}
	
}

```