```haml
%div{"x-data" => "{ modelOpen: false }"}
    %button.bg-white.inline-flex.items-center.border.border-gray-200.px-1.py-1.rounded-full.h-9{'@click' => 'modelOpen =!modelOpen'} 
      open modal button
    = render 'lab_reports/shared/docapp_info'