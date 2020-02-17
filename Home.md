Welcome to the TigaEngine wiki!

Loader Class -----

`package com.tiga.git.engine.tigafunctions.utils;`

`import java.awt.image.BufferedImage;`
`import java.io.IOException;`

`import javax.imageio.ImageIO;`

`public class Loader {`

	`@SuppressWarnings("rawtypes")`
	`public static BufferedImage loadFromString(String path, Class c) {`
		
		`BufferedImage img = null;`
		
		`if (path != "") {`
			
			`try {`
			    `img = ImageIO.read(c.getResource(path));`
			`} catch (IOException e) {`
				
				`System.out.println("Failed to load " + path);`
				
				`System.exit(-1);`
				`return null;`
				
			`}`
			
		`}`
		
		`System.out.println("Loaded " + path);`
		
		`if (path != "") {`
			
			`return img;`
			
		`} else {`
			
			`return null;`
			
		`}`

	`}`
	
`}`

------------
