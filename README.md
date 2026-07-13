# -example-from-Generate-Processing
     void setup(){size(WIDTH, HEIGHT);  background(64);  stroke(35,72,136, 192);}void draw(){  if(mousePressed){  float d = dist(mouseX, mouseY, pmouseX, pmouseY);  if(d > 0) strokeWeight(log(d));  line(mouseX, mouseY, pmouseX, pmouseY);  }}
