# 1. What is Processing and what is it for?
The best way to learn about Processing is to take a look at the [Processing Website](https://processing.org/). Download it, install it, run some cool examples.

# 2. Cool Examples:
## Interactive Design
* Try load Yellowtail from Example codes. It locates at Demo->Graphics->Yellowtail
* **(Seems the kids loves this Visual Interactivity, they immediately try to create by themselves!)** 
![](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/Lesson08_01.png)
![](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/Lesson08_02.png)
![](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/Lesson08_03.png)

## Data Visualisation
* This [tutorial](http://www.ibm.com/developerworks/library/os-datavis/index.html) has explained how to visualise the data from Math perspective.

* You also can see some very interesting examples [here](http://openprocessing.org/collection/1122).

# 3. What do we create today?
## 1. It always start as
<Pre>
    void setup()
    {
        size(displayWidth,displayHeight);
    }
    void draw()
    {
        ellipse(width/2,height/2,100,100);
    }
</Pre>
* Instructions inside setup(){} only read(execute) once
* Instructions inside draw(){} will be repeatedly read.
* ellipse is the function that draw a ellipse. It draws at (x,y) (width/2,height/2) and the height and width are (100,100)

## 2. Let us make the ellipse inflate
* We need a Variable: inflation. Variable is something that changes over time.
<Pre>
    int inflation = 0;
    void setup()
    {
        size(displayWidth,displayHeight);
    }
    void draw()
    {
        ellipse(width,height,100+inflation,100+inflation);
        inflation += 10;
    }
</Pre>

## 3. Add some controls, don't let is inflate outside the screen
<Pre>
    int inflation = 10;
    void setup()
    {
        size(displayWidth,displayHeight);
    }
    void draw()
    {
        background(0);
        ellipse(width/2,height/2, inflation,inflation);
        inflation += 10;
    
        if(inflation > height)
        {
           inflation = 10; 
        }
    }
</Pre>
## 4.Make it colourful
<Pre>
    fill(100,0,0);
    ellipse(width/2,height/2, inflation,inflation);
</Pre>
* Question: How to make it inflate faster or slower?

* But what they created are always beyond your imagination (>^o^<). They are so happy with their computer generated dynamic graphs first time in their lift time!
![](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/processing_painting_alina_clarity.jpg)
![](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/processing_painting_michael_juran.jpg)
![](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/processing_paint_zhenneng.jpg)
## 5. Adding some interactivity?
* Follow the mouse - mouseX, mouseY!
<Pre>    ellipse(mouseX,mouseY, inflation,inflation); </Pre>

* A hotspot or a button!
<Pre>
    int inflation = 10;
    String button = "Button";
    int x=width/2;
    int y=height/2;

    void setup()
    {
       x=width/2;  
       y=height/2;

       size(640,480);
    }
    void draw()
    {
        background(0);
    
        stroke(0);
        fill(100,0,0);

        ellipse(x, y, inflation, inflation);
    
        inflation += 10;
   
        if(inflation > 500)
        {
           inflation = 20; 
        }
    
        fill(#cccccc);
        rect(width/2-100, height/2-50, 200, 100);
    
        fill(0);
        textSize(50);
        textAlign(CENTER);
        text("Button", width/2, height/2+20);
    
        if(mouseX > width/2-100 && mouseX < width/2 +100)
        {
           if(mouseY > height/2-50 && mouseY <   height/2 + 50)
           {
               x += random(-10, 10);
               y += random(-10, 10);
           }
        }
    }
</Pre>
Congratulations! You have gone this far!
![This is how it looks like](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/ProcessingLessonOne.png)