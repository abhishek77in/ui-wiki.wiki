```haml
%div{"x-data" => "{ modelOpen: false }"}
    %button.bg-white.inline-flex.items-center.border.border-gray-200.px-1.py-1.rounded-full.h-9{'@click' => 'modelOpen =!modelOpen'} 
      open modal button
    %template{"x-teleport" => "body"}
  .fixed.inset-0.z-2000.overflow-y-auto{"x-show" => "modelOpen"}
    .flex.items-end.justify-center.min-h-screen.px-4.text-center.md:items-center
      .fixed.inset-0.transition-opacity.bg-slate-700.bg-opacity-40{"x-clock"=> "", "@click" => "modelOpen = false", "x-transition:enter" => "transition ease-out duration-300 transform", "x-transition:enter-start" => "opacity-0", "x-transition:enter-end"=>"opacity-100", "x-transition:leave"=>"transition ease-in duration-200 transform", "x-transition:leave-start"=>"opacity-100", "x-transition:leave-end"=>"opacity-0" }
      .inline-block.w-full.max-w-3xl.my-20.overflow-hidden.text-left.transition-all.transform.bg-white.rounded-lg.shadow-xl.2xl:max-w-2xl{"x-clock"=> "","x-show"=>"modelOpen","x-transition:enter"=>"transition ease-out duration-300 transform", "x-transition:enter-start" => "opacity-0 translate-y-4 sm:translate-y-0 sm:scale-95", "x-transition:enter-end"=>"opacity-100 translate-y-0 sm:scale-100", "x-transition:leave"=>"transition ease-in duration-200 transform", "x-transition:leave-start"=>"opacity-100 translate-y-0 sm:scale-100", "x-transition:leave-end"=>"opacity-0 translate-y-4 sm:translate-y-0 sm:scale-95" }
        .px-5.py-4.border-b.border-gray-200.bg-slate-50
          .flex.items-center.justify-between.space-x-4
            .inline-flex.items-center
              %h1.text-lg.font-medium.text-slate-800.mb-0 Labsmart mobile app for doctors
              .inline-flex.items-center.ml-2.text-blue-600.bg-blue-100.px-2.py-1.rounded-lg
                .text-sm.font-medium
                  BETA
            %button.text-gray-500.hover:text-gray-700{"@click"=>"modelOpen = false"}
              = raw x_circle_icon('h-6 w-6')
        .p-5 
          .pb-4.border-b.border-gray-200 
            //1
            .flex.items-center
              - if @doctor_access.blank?
                .text-sm.font-medium.text-gray-900
                  Invite #{@referrer.full_name} to use Labsmart DocApp.
                %a.white-btn-es.ml-auto{:href => new_doctor_invitation_path(doctor_invitation: {referrer_id: @referrer.id}), target: '_blank'}
                  Invite
                  = raw arrow_right_sm("h-4 w-4 ml-2")
              - elsif @doctor_access.access_granted?
                .text-sm.font-medium.text-gray-900
                  #{@referrer.full_name} has live access.
              - else
                .text-sm.font-medium.text-gray-900
                  #{@referrer.full_name}'s access has been revoked.
                
            //2
            -# .flex.items-center
            -#   .text-sm.font-medium.text-gray-900
            -#     Invite Dr.John doe to use Labsmart DocApp
            -#   %a.ml-auto.inline-flex.items-center.text-sm.text-blue-600.hover:text-blue-700
            -#     = raw refresh_icon("h-5 w-5 mr-1")
            -#     Resend invite
            

          .py-4.border-b.border-gray-200
            .flex.itesms-center
              %div
                %img{src:'https://res.cloudinary.com/dgk7g7obu/image/upload/v1677234673/ls_doc_rrffve.png'}
              .ml-4
                .text-base.text-gray-900.font-medium
                  Labsmart DocApp
                .text-sm.text-gray-700 
                  Share live access to cases and reports with Doctor. 
              .ml-auto
                %a.white-btn-es.wsn{href: invited_doctor_accesses_path, target: '_blank'}
                  Manage access

            .inline-flex.items-center.gap-4.mt-5
              %a.white-btn-es.text-green-500.hover:text-green-600{href: 'https://play.google.com/store/apps/details?id=com.labsmart.doctorloginlabsmart', target: '_blank'}
                = raw play_store_logo("h-4 w-4 mr-2")
                View app Information
              %a.text-sm.text-blue-600.hover:text-blue-700.inline-flex.items-center.font-medium{href: 'https://api.whatsapp.com/send?text=Try%20Labsmart%20DocApp%20-%20https://play.google.com/store/apps/details?id=com.labsmart.doctorloginlabsmart', target: '_blank'}
                = raw share_icon("h-5 w-5 mr-1")
                Share APP
            - if !current_plan.premium?
              .text-sm.text-gray-700.mt-4
                .inline-flex.items-center
                  = raw info_hero_icon('h-4 w-4 text-gray-500 mr-1')
                  %span
                    %a.underline.text-blue-600.inline-flex.items-center.ml-1.mr-1{:href => upgrade_select_plan_path, target: '_blank'}
                      Upgrade 
                  to premium plan to invite more than 5 doctors.
                
          .pt-4
            .flex.flex-col.gap-4
              %div
                .text-sm.text-gray-700.font-medium.mb-1
                  How to give live access?
                .text-sm.text-gray-700 
                  The invited doctors can signup using the invite code sent by the laboratory to their email.
              %div
                .text-sm.text-gray-700.font-medium.mb-1
                  What information is shared with the doctor?
                .text-sm.text-gray-700 
                  Doctor can view the information like patient name, age, gender along with investigations registered by the laboratory. Doctor can also view and download reports for registered cases.
