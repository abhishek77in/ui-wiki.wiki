```haml
%div{"x-data" => "{ modelOpen: false }"}
    %button.bg-white.inline-flex.items-center.border.border-gray-200.px-1.py-1.rounded-full.h-9{'@click' => 'modelOpen =!modelOpen'} 
      .inline-flex.items-center.justify-center.bg-blue-50.p-1.rounded-full.h-7.w-7.relative
        = raw doctor_blue_icon("h-4 w-4")
      .text-xs.text-gray-700.ml-2.font-medium
        Provide live access
      .ml-1.text-xs.font-medium.inline-flex.items-center
        = raw chevron_down_icon("h-4 w-4 text-gray-500")
    %template{"x-teleport" => "body"}
      .fixed.inset-0.z-2000.overflow-y-auto{"x-show" => "modelOpen"}
        .flex.items-end.justify-center.min-h-screen.px-4.text-center.md:items-center
          .fixed.inset-0.transition-opacity.bg-slate-700.bg-opacity-40{"x-clock"=> "", "@click" => "modelOpen = false", "x-transition:enter" => "transition ease-out duration-300 transform", "x-transition:enter-start" => "opacity-0", "x-transition:enter-end"=>"opacity-100", "x-transition:leave"=>"transition ease-in duration-200 transform", "x-transition:leave-start"=>"opacity-100", "x-transition:leave-end"=>"opacity-0" }
          .inline-block.w-full.max-w-3xl.my-20.overflow-hidden.text-left.transition-all.transform.bg-white.rounded-lg.shadow-xl.2xl:max-w-2xl{"x-clock"=> "","x-show"=>"modelOpen","x-transition:enter"=>"transition ease-out duration-300 transform", "x-transition:enter-start" => "opacity-0 translate-y-4 sm:translate-y-0 sm:scale-95", "x-transition:enter-end"=>"opacity-100 translate-y-0 sm:scale-100", "x-transition:leave"=>"transition ease-in duration-200 transform", "x-transition:leave-start"=>"opacity-100 translate-y-0 sm:scale-100", "x-transition:leave-end"=>"opacity-0 translate-y-4 sm:translate-y-0 sm:scale-95" }
            .px-5.py-4.border-b.border-gray-200.bg-slate-50
              .flex.items-center.justify-between.space-x-4
                .inline-flex.items-center
                  %h1.text-lg.font-medium.text-slate-800.mb-0 Labsmart mobile app for doctors
                %button.text-gray-500.hover:text-gray-700{"@click"=>"modelOpen = false"}
                  = raw x_circle_icon('h-6 w-6')
            .p-5 
              //1
              %h1 content