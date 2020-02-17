`package com.tiga.git.engine;

import org.lwjgl.glfw.GLFW;
import org.lwjgl.glfw.GLFWVidMode;
import org.lwjgl.opengl.GL;
import org.lwjgl.opengl.GL11;

public class Window {

	private int width, height;
	private String title;
	private long window;
	
	public Window(int width, int height, String title) {
		
		this.width = width;
		this.height = height;
		this.title = title;
		
	}
	
	public void create() {
		
		if (!GLFW.glfwInit()) {
			
			System.err.println("err: GLFW.glfwInit() could not be started.");
			return;
			
		} else {
			
			window = GLFW.glfwCreateWindow(width, height, title, 0, 0);
			if (window == 0)  {
				
				System.err.println("err: GLFW.glfwCreateWindow() could not create the window.");
				return;
				
			} else {
				
				GLFWVidMode videoMode = GLFW.glfwGetVideoMode(GLFW.glfwGetPrimaryMonitor());
				GLFW.glfwSetWindowPos(window, (videoMode.width() - width) / 2, (videoMode.height() - height) / 2);
				GLFW.glfwMakeContextCurrent(window);
				GL.createCapabilities();
				GL11.glEnable(GL11.GL_DEPTH_TEST);
				
		        GL11.glEnable(GL11.GL_TEXTURE_2D);               
		         
		        GL11.glClearColor(0.0f, 0.0f, 0.0f, 0.0f);          
		         
		        GL11.glEnable(GL11.GL_BLEND);
		        GL11.glBlendFunc(GL11.GL_SRC_ALPHA, GL11.GL_ONE_MINUS_SRC_ALPHA);
		         
		        GL11.glMatrixMode(GL11.GL_MODELVIEW);
		 
		        GL11.glMatrixMode(GL11.GL_PROJECTION);
		        GL11.glLoadIdentity();
		        GL11.glOrtho(0, width, height, 0, 1, -1);
		        GL11.glMatrixMode(GL11.GL_MODELVIEW);
				
				GLFW.glfwShowWindow(window);
				GLFW.glfwSwapInterval(1);
				
			}
			
		}
		
	}
	
	public void destroy() {
		
		GLFW.glfwWindowShouldClose(window);
		GLFW.glfwDestroyWindow(window);
		GLFW.glfwTerminate();
		
	}
	
	public void update() {
		
		GLFW.glfwPollEvents();
		
	}
	
	public void swapBuffers() {
		
		GLFW.glfwSwapBuffers(window);
		
	}
	
	public Boolean shouldClose() {
		
		return GLFW.glfwWindowShouldClose(window);
		
	}
	

}
`