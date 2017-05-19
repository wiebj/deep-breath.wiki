### Attendee: 
Qign, Huiying, Sophia, Jingjing, Wen, Meg

### Milestones: an initial version by May 31st

### Minutes:
 * Walk thru to-do list 
     * Apply a VM in yellow zone and set up https to solve iOS issue - done
     * Evaluate OCR tools － select pyocr as our solution. will develop rest apis to package 
     * Find a solution to locate a indoor shop - done
     * Refine data model and populate sample data － done, need verification in web app
     * Study image compression solutions - done
     * Develop simple user management models - ongoing
 * Team updated work status: 
   * Web Application Development
     * Identified image compression solutions
     * Implement UI for image upload
     * Issue: how to display the layer
   * Data Management & Analytics
     * Developing data sampling app to store data into 
     * Refined data model and inserted sample data into mongodb
   * OCR recognition
     * selected pyocr as our solution. 
     * will develop REST APIs
     * will test pyocr with our testing images
     * images will be stored into file system
     * issues: how to map recognized data into our measurements? 

### To-dos: 
* Explore a solution to display measurement results as highlighted area- Huiying/Wen
* Test image compression tool with our measurement images － Wen
* Load data from db and display them on the map - Huiying/Meg/Jingjing
* Validate data model and populate sample data － Meg & Jingjing
* Import sample data into Elasticsearch - Meg
* Implement REST API for ocr reconition with pyocr - Qing
* test pyocr with our measurement images and tune parameters for better results - Sophia
* Each group will push forward the work and update progresses in next meeting -All