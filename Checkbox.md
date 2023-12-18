
![Screenshot 2023-12-18 at 2 18 17 PM](https://github.com/abhishek77in/ui-wiki/assets/56148328/32c62ad6-9594-4aa8-865d-59bc1ea68ce4)

```haml
-# Normal checkbox with label
.inline-flex.items-center
  %input.mb-0.mr-2.bg-white.appearance-none.w-4.h-4.border.border-gray-300.rounded.text-blue-500.focus:ring-blue-500.shadow-sm.flex-shrink-0{:type => "checkbox"}
  %div
    .text-gray-700.text-sm.inline-flex.font-medium.items-center
      Label text here

-# Inline checkbox with label
.flex.items-center.mb-2.py-2
  .w-28
    %label.text-sm.text-gray-700.font-medium Label text here
  .flex-grow
    %input.mb-0.mr-2.bg-white.appearance-none.w-4.h-4.border.border-gray-300.rounded.text-blue-500.focus:ring-blue-500.shadow-sm.flex-shrink-0{:type => "checkbox"}
```
