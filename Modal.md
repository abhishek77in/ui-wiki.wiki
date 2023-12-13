
![Screenshot 2023-12-13 at 3 22 51 PM](https://github.com/abhishek77in/ui-wiki/assets/56148328/4739317e-3a97-4f96-99de-8229b069c294)

Using alpine JS the below code can be used to open modal on click of button.
```haml
%div{"x-data" => "{ modelOpen: false }"}
    %button.bg-white.inline-flex.items-center.border.border-gray-200.px-1.py-1.rounded-full.h-9{'@click' => 'modelOpen =!modelOpen'} 
      modal open button
    %template{"x-teleport" => "body"}
      .fixed.inset-0.z-2000.overflow-y-auto{"x-show" => "modelOpen"}
        .flex.items-end.justify-center.min-h-screen.px-4.text-center.md:items-center
          .fixed.inset-0.transition-opacity.bg-slate-700.bg-opacity-40{"x-clock"=> "", "@click" => "modelOpen = false", "x-transition:enter" => "transition ease-out duration-300 transform", "x-transition:enter-start" => "opacity-0", "x-transition:enter-end"=>"opacity-100", "x-transition:leave"=>"transition ease-in duration-200 transform", "x-transition:leave-start"=>"opacity-100", "x-transition:leave-end"=>"opacity-0" }
          .inline-block.w-full.max-w-3xl.my-20.overflow-hidden.text-left.transition-all.transform.bg-white.rounded-lg.shadow-xl.2xl:max-w-2xl{"x-clock"=> "","x-show"=>"modelOpen","x-transition:enter"=>"transition ease-out duration-300 transform", "x-transition:enter-start" => "opacity-0 translate-y-4 sm:translate-y-0 sm:scale-95", "x-transition:enter-end"=>"opacity-100 translate-y-0 sm:scale-100", "x-transition:leave"=>"transition ease-in duration-200 transform", "x-transition:leave-start"=>"opacity-100 translate-y-0 sm:scale-100", "x-transition:leave-end"=>"opacity-0 translate-y-4 sm:translate-y-0 sm:scale-95" }
            .px-5.py-4.border-b.border-gray-200.bg-slate-50
              .flex.items-center.justify-between.space-x-4
                .inline-flex.items-center
                  -# Heading container
                  %h1.text-lg.font-medium.text-slate-800.mb-0 Modal heading
                %button.text-gray-500.hover:text-gray-700{"@click"=>"modelOpen = false"}
                  = raw x_circle_icon('h-6 w-6')
            -# Body container
            .p-5 
              %h1 Html/Haml content goes here.