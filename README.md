# devops-006-lesson3
# DevOps Conception Class
- Student: Sean Sovannrith
-           Vuth Brosleap
-           Ngov Phalla

## Lesson 2: My CI/CD pipeline
- Project: [Flutter app + Laravel API]
- Trigger: [Push to practice branch]
- Target: [Staging + test device]

### Pipeline design
Develop -> Test -> Prepare Release -> Deploy -> Feedback
1. Develop: Code API api/document/submit +upload document | Developer | Committed Code
2. Test: Call API api/document +upload document | Developer and Tester | Test result
3. Prepar Release: tag app version v1.0.0 and build APK | Developer | Tagged code + APK
4. Deploy: deploy API + Install APK | Operations and Tester | Running Test app

### Controls
On test/build failure: ... | Release approval by: ...
After deployment, check: ... | If it fails: ...
Feedback for the next change: ...
Optional drawing: ![My pipeline](pipeline.png)
