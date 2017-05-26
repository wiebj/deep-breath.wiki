### Attendee: 
Qing, Huiying, Sophia, Jingjing, Wen, Meg

### Milestones: an initial version by May 31st

### Minutes:
 * Walk thru to-do list 
     * Explore a solution to display measurement results as highlighted area- Map service can't support this. we'll use icons to show results.
     * Test image compression tool with our measurement images －done (3MB->180KB), Qing & Sophia will test the compressed images. 
     * Load data from db and display them on the map - Done
     * Validate data model and populate sample data － done
     * Import sample data into Elasticsearch - had a solution to port data from mongodb to es and testing in the environment know. 
     * Implement REST API for ocr reconition with pyocr - had errors to set up pyocr
     * test pyocr with our measurement images and tune parameters for better results - pending for environment setup
 * Team updated work status: 
   * Web Application Development
     * complete image upload module
     * show results on map with icon
     * can save and read data from mongodb
     * Issue: need fix layer selection issue
   * Data Management & Analytics
     * verify data model with Huiying 
     * sample data into mongodb
     * have a solution to port data from mongodb to es
   * OCR recognition
     * met issue to set up pyocr on Ubuntu/windows
     * set up an environment on Ubuntu
     * issues: recognition quality needs improve

### To-dos: 
* Solve floor info acquisition issue - Huiying/Wen
* Implement the measurement upload form to allow users input measurement or upload images - Huiyi
* Set up the tool to import data from mongodb to ES - Meg
* Develop the grok filter to index measurement data - Jingjing/Meg
* Design the REST API and integration with web app - Qing
* Test embeded OCR on Ubuntu with our measurement images and tune parameters for better results - Sophia/Qing
* Each group will push forward the work and update progresses in next meeting -All