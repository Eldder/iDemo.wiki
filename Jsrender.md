jsrender template to header of 2 lines .
~~~html
  <script id="personTemplate" type="text/x-jsrender">
    <thead>
      <tr>
        {{for group}}
          {{if items}}
            <th colspan="{{:items.length}}">{{:title}}</th>
          {{else}}
            <th rowspan="2">{{:title}}</th>
          {{/if}}
        {{/for}}
      </tr>
      <tr>
        {{for group}}
          {{if items}}
            {{for items}}
            <th>{{:title}}-{{:#index}}</th>
            {{/for}}
          {{/if}}
        {{/for}}
      </tr>
    </thead>
  </script>
~~~

group data render & prepend to table before datatables made 
~~~
      var title = [
        { data:'', title: "索引编号" },
        {
          data:'', title: "参数", items: [
            { data:'', title: "参数1" },
            { data:'', title: "参数2" },
          ]
        },
        {
          data:'', title: "中间结果", items: [
            { data:'', title: "最大值" },
            { data:'', title: "最小值" },
          ]
        },
        { data:'', title: "返回值" },
        { data:'', title: "字段说明" },
      ];

      $('#example2').prepend($('#personTemplate').render({ group: title }));
~~~

Demo after datatables made

![image](https://user-images.githubusercontent.com/6821171/234230644-316ff6df-cbfb-4e43-8f2e-34826b215d44.png)
