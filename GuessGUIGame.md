On Eclipse Neon, there is no default WindowsBuilder, add the following url to the installing software sites list:
[http://download.eclipse.org/windowbuilder/WB/release/4.6/](http://download.eclipse.org/windowbuilder/WB/release/4.6/)
. Then "Select All", and keep clicking "Next".
  
  

Use JFrame to design the UI: `import javax.swing.JFrame;`


Usage of Java WindowBuilder is almost the same as the Visual Studio.
When you double click the UI, IDE will generate related event handling code skeleton automatically for you.

This game allows the users to select a number between 1..100, therefore a random target generator is needed.  
`target = (int)(Math.random() * 100 + 1);` 

When the UI design is done, remember to set the size and make the window visible on the screen.
Simply add these codes in the main function.  
`game.setSize(new Dimension(520, 300));`  
`game.setVisible(true);`

Button evenet:
<pre>
btnGuess.addActionListener(new ActionListener() {
	public void actionPerformed(ActionEvent arg0) {
		checkGuess();
	}
});
</pre>

To enhance the user experience, if the user type the guessing number and type "Enter",
app should be able to execute the checking process regardless the button is clicked or not.
So developer need to capture the events subject to the textField which is used for number guessing.
<pre>
tfGuess.addActionListener(new ActionListener() {
	public void actionPerformed(ActionEvent e) {
		checkGuess();
	}
});
</pre>
