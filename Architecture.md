# Packages

* **javafx.animation**
transition based animations such as fill, fade, rotate etc

* **javafx.application**
contains classes for application lifecyle

* **javafx.css**
contains css styling 

* **javafx.event**
contains classes and interfaces to handle events

* **javafx.geometry**
contains classes to define 2D objects

* **javafx.stage**
holds top level container classes

* **javafx.scene**
contains many classes and interfaces to support scene graph

# Scene Graph
It is the starting point in the GUI applications. It holds application primitives named as **nodes**.
A node may be a graphical element, or a container , or a media element etc.
A **collection of nodes** make a **scene graph**.
The parent is the root node.
A node with children is a branch node.
A node without children is a leaf node.

# Application Structure
JavaFX has three major components Stage, Scene and Nodes.

## Stage
A stage (a window) contains all the objects of a JavaFX application.
## Scene
A scene represents the physical contents of a JavaFX application. It contains all the contents of a scene graph. 
## Scene Graph
A scene graph is a tree-like data structure (hierarchical) representing the contents of a scene. In contrast, a node is a visual/graphical object of a scene graph.

# Application

```diff
- public class JavafxSample extends Application {  
-   @Override     
-  public void start(Stage primaryStage) throws Exception { 
-      /* 
-      Code for JavaFX application. 
-     (Stage, scene, scene graph) 
-      */       
-   }         
-   public static void main(String args[]){           
-      launch(args);      
-   } 
-} 
```

Within the start() method, in order to create a typical JavaFX application, you need to follow the steps given below:

Prepare a scene graph with the required nodes.

Prepare a Scene with the required dimensions and add the scene graph (root node of the scene graph) to it.

Prepare a stage and add the scene to the stage and display the contents of the stage.

[Source](https://www.tutorialspoint.com/javafx/javafx_application.htm)