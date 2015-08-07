Welcome to the My-Project wiki!

angular.module('common.directives.elements',[])
        .directive('bErrorHolder',function(){
                return {
                    transclude:true,
                    scope:{
                        errorTitle:"@errorTitle",
                        errorMsg:"@errorMsg"
                    },
                    template:[ '<div>',
                                '<p class="message">' ,
                                    '<em>{{errorTitle}}</em>',
                                    '{{errorMsg}}',
                                '</p>',
                                '<div ng-transclude></div>',
                                '</div>'
                            ].join('')
                }
        })
        .directive('bInput',[ function(){
                return{
                    restrict:'E',
                    replace:true,
                    template:[
								  '<div class="field-row message-region">',
                                  '<label for="bName">{{bLabel}}</label>',
								  '<input name="{{bName}}" type="{{bType}}" value="{{bValue}}" id="bName" > ' ,
								  '</div>'
								].join('')
                    , scope: {
                        bName:'@bName',
                        bValue:'@bValue',
                        bLabel:'@bLabel',
                        bType:'@bType'
                    }

                    ,link:function(scope,element,attrs,ctrl){
                    }
                }
        }])

    .directive('bCheckbox',[ function(){
                return{
                    restrict:'E',
                    //replace:false,
                    template:[
                                '<input type="{{bType}}" name="{{bName}}" value="{{bValue}}" id="bName">',
                                '<label for="bName">{{bLabel}}</label>'

                                ].join('')
                    , scope: {
                        bName:'@bName',
                        bValue:'@bValue',
                        bLabel:'@bLabel',
                        bType:'@bType'
                    }

                    ,link:function(scope,element,attrs,ctrl){
                    }
                }
    }])

    .directive('bBlock',[ function(){
        return{
            restrict:'E',
            replace:true,
            template:[
                ' <fieldset class="{{className}}">',
                ' <legend class="label access">{{bLabel}}</legend>',
                '<div class="field-row message-region">',
                '</div>',
                '</fieldset>'
            ].join('')
            , scope: {
                bLabel:'@bLabel',
                arrange:'@arrange'

            }

            ,link:function(scope,element,attrs,ctrl){
                if(scope.arrange==="vertical")
                {
                    scope.className="label";
                }
                else if(scope.arrange==="horizontal")
                {
                    scope.className="label horizontal";
                }


                //alert(scope.className);
            }
        }
    }])


    .directive('bRadiobutton',[ function(){
        return{
            restrict:'E',
            replace:true,
            template:[
                '<div class="field-row message-region">',
                '<input type="{{bType}}" name="{{bName}}" value="{{bValue}}" id="bName">',
                '<label for="bName">{{bLabel}}</label>',
                '</div>'
            ].join('')
            , scope: {
                bName:'@bName',
                bValue:'@bValue',
                bLabel:'@bLabel',
                bType:'@bType'
            }

            ,link:function(scope,element,attrs,ctrl){
                //if(scope.arrange=horizontal){

                //}
            }
        }
    }])


