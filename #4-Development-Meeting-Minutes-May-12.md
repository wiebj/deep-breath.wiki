### Attendee: 
Qign, Huiying, Wen, Sophia, Meg

### Minutes:
 * Walk thru to-do list 
     * Deploy the app into our server - done, available@ http://9.186.91.114
     * Evaluate OCR tools and recommend a solution  － we decide to recognize pictures at server side via OCR liberay. 
     * Define data analysis scenarios  － done. we defined anomaly detection (anomalous data points and anomalous users)
     * UX design by use cases (e.g. excat indoor store, explore on map, recommendation list) - open
     * Find a solution for Wechat ID integration - need stamped certificate and decide to implement simple user mgmt
 * Team updated work status: 
   * Web Application Development
     * deployed the app to our server. it can be access via http://9.186.91.114
     * Implment UI for image upload
     * Got feedback from ANav and indoor API is not publicly available 
     * We-chat identity service needs stamped certificate. we decided to implement simple user management capability.
   * Data Management & Analytics
     * Refined data models based on the ANav data we can get
     * defined first batch scenarios for anomaly detection - anomalous data detection and anomalous user detection
   * OCR recognition
     * Image direction may impact the recognition quality. In first version, we'll rely on end users to ensure the image quality and directions.  
     * will try open source libraries to recognize at server side.  
     * Need solutions to mediate accuracy gap. 

### To-dos: 
* Apply a VM in yellow zone and set up https to solve iOS issue - Meg/Huiying
* Evaluate OCR tools － Qing & Sophia
* Find a solution to locate a indoor shop -Huiying & Wen
* Refine data model and populate sample data － Meg & Jingjing
* Study image compression solutions - Wen
* Develop simple user management models - Huiying
* Each group will push forward the work and update progresses in next meeting -All