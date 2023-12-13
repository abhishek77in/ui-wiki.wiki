![](https://res.cloudinary.com/dgk7g7obu/image/upload/v1702454684/wiki/Screenshot_2023-12-13_at_1.33.58_PM_clktaj.png)
```haml
.max-w-lg
    .mb-4
      %label.text-sm.text-gray-700.mb-1 Normal input
      %input.text-sm.h-9.w-full.bg-white.border.border-gray-300.rounded-md.py-2.px-4.shadow-sm.text-gray-700.focus:border-blue-500.focus:ring-blue-500{:type => "text"}/

    .mb-4
      %label.text-sm.text-gray-700.mb-1.mb-1 Warning
      %input.text-sm.h-9.w-full.bg-white.border.border-gray-300.rounded-md.py-2.px-4.shadow-sm.text-gray-700.border-yellow-300.focus:border-yellow-500.focus:ring-yellow-500{:type => "text"}/
      .flex.items-center.mt-1
        = raw exclaimation_hero_icon('h-4 w-4 mr-2 text-yellow-500')
        .text-yellow-500.text-sm This is warning message.
      
    .mb-4
      %label.text-sm.text-gray-700.mb-1 Error
      %input.text-sm.h-9.w-full.bg-white.border.border-gray-300.rounded-md.py-2.px-4.shadow-sm.text-gray-700.border-red-300.focus:border-red-500.focus:ring-red-500{:type => "text"}/
      .flex.items-center.mt-1
        = raw exclamation_circle_outline('h-4 w-4 mr-2 text-red-500')
        .text-red-500.text-sm This is error message.

    .mb-4
      %label.text-sm.text-gray-700.mb-1 sucess
      %input.text-sm.h-9.w-full.bg-white.border.border-gray-300.rounded-md.py-2.px-4.shadow-sm.text-gray-700.border-green-300.focus:border-green-500.focus:ring-green-500{:type => "text"}/
      .flex.items-center.mt-1
        = raw check_circle_outline('h-4 w-4 mr-2 text-green-500')
        .text-green-500.text-sm This is sucess message.