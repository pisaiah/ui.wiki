Comparison vs java.

iui:
```v
mut window := ui.make_window(
	title: 'My App'
)

// Create Button
mut btn := ui.button(
	text: 'A Button'
)
btn.subscribe_event('mouse_up', on_click_event)

// Add Button to Window & Run
window.add_child(btn)
window.gg.run() 
```

Java:
```java
JFrame f = new JFrame("My App");

JButton btn = new JButton("A Button");
btn.addActionListener(ev -> { on_click_event(ev) });
f.add(btn);

f.setVisible(true)
```