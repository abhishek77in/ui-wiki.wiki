```haml
%div{"x-data" => "{ modelOpen: false }"}
    %button.bg-white.inline-flex.items-center.border.border-gray-200.px-1.py-1.rounded-full.h-9{'@click' => 'modelOpen =!modelOpen'} 
      .inline-flex.items-center.justify-center.bg-blue-50.p-1.rounded-full.h-7.w-7.relative
        = raw doctor_blue_icon("h-4 w-4")
      .text-xs.text-gray-700.ml-2.font-medium
        Provide live access
      .ml-1.text-xs.font-medium.inline-flex.items-center
        = raw chevron_down_icon("h-4 w-4 text-gray-500")
    = render 'lab_reports/shared/docapp_info'