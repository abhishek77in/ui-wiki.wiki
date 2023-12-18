
![Screenshot 2023-12-18 at 2 07 40 PM](https://github.com/abhishek77in/ui-wiki/assets/56148328/4df55b00-03a9-4a02-b7b9-aec691042b0b)

### Normal buttons
```haml
# Primary button (Blue)
-# Extra Small
%button.primary-btn-es.focus:ring-blue-500 Extra small
-# Small
%button.primary-btn-sm.focus:ring-blue-500 small
-# Base
%button.primary-btn-base.focus:ring-blue-500 Base
-# Large
%button.primary-btn-lg.focus:ring-blue-500 Large
-# Extra large
%button.primary-btn-extra.focus:ring-blue-500 Extra large

# Secondary button (white)
-# Extra small
%button.white-btn-es.focus:ring-blue-500 Extra small
-# Small
%button.white-btn-sm.focus:ring-blue-500 Small
-# Base
%button.white-btn-base.focus:ring-blue-500 Base
-# Large
%button.white-btn-lg.focus:ring-blue-500 Large
-# Extra large
%button.white-btn-extra.focus:ring-blue-500 Extra large

```
![Screenshot 2023-12-18 at 2 07 50 PM](https://github.com/abhishek77in/ui-wiki/assets/56148328/adcefde4-5148-42ab-ac39-f0661ad53546)
### Buttons with icons
```haml
# Primary button (Blue)
-# Extra small
%button.primary-btn-es.focus:ring-blue-500
  = raw plus("h-4 w-4 mr-2")
  Extra small
-# Small
%button.primary-btn-sm.focus:ring-blue-500
  = raw plus("h-4 w-4 mr-2")
  Small
-# Base
%button.primary-btn-base.focus:ring-blue-500 
  = raw plus("h-4 w-4 mr-2")
  Base
-# Large
%button.primary-btn-lg.focus:ring-blue-500
  = raw plus("h-4 w-4 mr-2")
  Large
-# Extra large
%button.primary-btn-extra.focus:ring-blue-500 
  = raw plus("h-4 w-4 mr-2")
  Extra large

# Secondary button (white)
-# Extra small
%button.white-btn-es.focus:ring-blue-500
  = raw plus("h-4 w-4 mr-2")
  Extra small
-# Small
%button.white-btn-sm.focus:ring-blue-500
  = raw plus("h-4 w-4 mr-2")
  Small
-# Base
%button.white-btn-base.focus:ring-blue-500 
  = raw plus("h-4 w-4 mr-2")
  Base
-# Large
%button.white-btn-lg.focus:ring-blue-500
  = raw plus("h-4 w-4 mr-2")
  Large
-# Extra large
%button.white-btn-extra.focus:ring-blue-500 
  = raw plus("h-4 w-4 mr-2")
  Extra large
```