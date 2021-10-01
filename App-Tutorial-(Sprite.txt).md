# Imports
these libraries must be imported into whatever class you apply the sprite to
* java.awt.polygon
* java.awt.List
* java.awt.ArrayList
* java.awt.Point
* java.awt.Color
# Custom Requirements
* **Trio:**  Trio is a custom generic used to store one polygon along with its fill and line colors. it can be found in the SRC folder of this repo and is free for use in your project. To import simply copy into the same folder as the class your sprite will be used in.
# Applying the sprite:
**DO THIS BEFORE CREATING A NEW SPRITE THE APP ONLY CREATES ONE FILE AND WILL OVERRIDE THE OLD ONE**
1. Open the Sprite.txt file created by the app.
2. Copy the contents into your class method that creates the sprite. (including or excluding the header comment).  
`By default the 'sprite' created will be stored in a  local variable called sprite you can either have this returned by the method or apply it directly to a variable of type List<Trio<Polygon, Color, Color>>`   
`The created code by default will require you to provide it a Point loc as the location of the sprite and a Point size as a scale factor these can be edited to use class variables or hard coded if preferred`
3. Rename the polygons and colors created. By default the code will simply work through c1-cN for colors and p0-pN for polygons, you should rename these to be more descriptive. (crtl-F and replace works well)
4. Create a method to draw the created polygons. As the created code stores its elements in a Trio class your old draw method will not work you will need to edit it to use the modified structure. Bellow is a suggestion.  
`for(Trio<Polygon, Color, Color> sprt : sprite) {`    
      `  g.setColor(sprt.getMiddle());`   
      `  g.fillPolygon(sprt.getLeft());`    
      `  g.setColor(sprt.getRight());`   
      `  g.drawPolygon(sprt.getLeft());`   
    `}`
5. At this point the app does not provide for custom line colors. If you wish to add a custom color you can edit the generated code to use a different color. The app also can't create circles arcs or other more complex shapes you can add these manually though via the code provided in the default sprites.
6. Small position adjustments: By default the app will create the sprite with its top left corner right on whatever point you provided as a loc. If you wish to adjust the position there are two 0's in the "locXY" variables creation these can be modified to shift it by single pixels