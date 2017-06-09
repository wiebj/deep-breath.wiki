### Attendee: 
Huiying, Sophia, Wen, Meg

### Latest version of apps
    深呼吸 Web APP - https://9.186.91.114
    Data dashboard - http://9.186.91.114:5601

### Minutes:
 * Team launched the web app via PC & mobile and tested the form-based indoor quality input
     * Found some bugs - 1) can't list 商铺 and only display ”1/2/3 下一页“； 2）can't input dot ‘.’
     * Team will test the app from now on and feedback Huiying the issues/comments/recommendation
 * Walk thru to-do list 
     * Solve floor info acquisition issue - done
     * Implement the measurement upload form to allow users input measurement or upload images - done
     * Set up the tool to import data from mongodb to ES - done
     * Develop the grok filter to index measurement data - done
     * Design the REST API and integration with web app - will check with Qing
     * Test embedded OCR on Ubuntu with our measurement images and tune parameters for better results - Sophia tested some images and recognition precision need to be improved
 * Team updated work status: 
   * Web Application Development
     * completed the first version development with a form-based indoor quality data input, image upload
     * need refine indoor air quality map & user registration & login function
     * need integrate with backend services e.g. ocr recognition service, data services
   * Data Management & Analytics
     * routed data from mongodb to es
     * need fix geopoint issue
     * need develop an api to recommend building based on shop address
   * OCR recognition
     * need complete api development and deployment
     * need test & tune the recognition accuracy 
     * need help integration with Web App

### To-dos: 
     * Play and test web app and feedback issues/comments via wechat/sametime/email (Hui Ying LG Gong)- All
     * Complete the first version of web app and fix issues - Huiying & Qiwen
     * Develop and test the OCR recognition APIs - Qing & Sophia
     * Test and tune OCR recognition APIs with original images and compressed images - Sophia
     * Develop an data service to match building based on shops' address - Meg & Jingjing
     * Integrate the app with data services - Huiying & Meg & Jingjing
     * Integrate the app with OCR recognition service - Huiying & Qing & Sophia 