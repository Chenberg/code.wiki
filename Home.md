[@web.resource value="aceUIgrid"/]

<script>
var pk_id;
var CgTablesData;//存放本页数据
//自适应宽度
var parent_column= $("._main_content");
function GetQueryString(name){
     var reg = new RegExp("(^|&)"+ name +"=([^&]*)(&|$)");
     var r = window.location.search.substr(1).match(reg);
     if(r!=null)return  unescape(r[2]); return null;
}

$(function(){
	pk_id=GetQueryString("id");//从url中获取key
	fk_id=GetQueryString("_fk_id");//从url中获取fkey;
	$("#component_id_fk").val(fk_id);//为外键字段赋值
	$(".sub_buttons").css("display","none");//初始化时隐藏子表按钮
	if(pk_id!=null){
		$("#CgTables_new").css("display","none");
		$(".page-header small span").text("修改");
		//为主键赋值
		$("#id").val(pk_id);
		//加载表单数据
		$.get("/eapcode.cgtablesdetail.phtml?viewId=json&id="+pk_id,function(data){
			//console.log(data);
			
			var jdata=jQuery.parseJSON(data);
			//console.log(jdata.rows);
			$("#name").val(jdata.name);
			$("#table_comment").val(jdata.table_comment);
			$("#java_name").val(jdata.java_name);
			$("#table_prefix").val(jdata.table_prefix);
			$("#table_type").val(jdata.table_type);
			$("#key_type").val(jdata.key_type);
			$("#table_desc").val(jdata.table_desc);
			
			$("#is_pagination").val(jdata.is_pagination).change();
			$("#is_tree").val(jdata.is_tree).change();
			if(jdata.is_tree=="Y"){
				$("#parent_id_column").removeAttr("disabled").rules("add", { required: true, messages: { required: "必填"} });
			}
			$("#parent_id_column_hid").val(jdata.parent_id_column);
			$("#tree_path").val(jdata.tree_path);
			$("#edit_mode").val(jdata.edit_mode);
			$("#form_mode").val(jdata.form_mode);
			$("#name_column_hid").val(jdata.name_column);
			$("#module_id").val(jdata.module_id);
			$("#default_sort_hid").val(jdata.default_sort);
			$("#default_order").val(jdata.default_order);
			$("#editable_sort_hid").val(jdata.editable_sort);
			$("#is_data_authority").val(jdata.is_data_authority).change();
			//console.log(jdata);
			//console.log(jdata.rows);
			CgTablesData=jdata.rows;
			console.log(CgTablesData);
			initSubTable();
		});
		$("#newtablebtn").css("display","none");
	}else{
		$("#CgTables_new").css("display","block");
		$("#CgTables_form_div").css("display","none");
	}
	//切换建表方式
	$("#handcreate").click(function(){
		$("#sqlcreate").toggleClass("btn-primary");
		$(this).toggleClass("btn-primary");
		$("#CgTables_new").css("display","none");
		$("#CgTables_form_div").css("display","block");
	});
	$("#sqlcreate").click(function(){
		$("#handcreate").toggleClass("btn-primary");
		$(this).toggleClass("btn-primary");
		$("#CgTables_new").css("display","block");
		$("#CgTables_form_div").css("display","none");
	});
	//校验全局设置
	$.validator.setDefaults({
   		debug: true,
		errorPlacement: function (error, element) {
			if(element.is('input[type=checkbox]') || element.is('input[type=radio]')) {
				var controls = element.closest('div[class*="col-"]');
				if(controls.find(':checkbox,:radio').length > 1) controls.append(error);
				else error.insertAfter(element.nextAll('.lbl:eq(0)').eq(0));
			}
			else if(element.is('.select2')) {
				error.insertAfter(element.siblings('[class*="select2-container"]:eq(0)'));
			}
			else if(element.is('.chosen-select')) {
				error.insertAfter(element.siblings('[class*="chosen-container"]:eq(0)'));
			}else
				error.appendTo(element.parent());
		},
		highlight: function (e) {
			$(e).closest('.form-group').removeClass('has-info').addClass('has-error');
		},
		success: function (e) {
			$(e).closest('.form-group').removeClass('has-error');
			$(e).remove();
		},

		errorElement: 'div',
		errorClass: 'help-block',
		focusInvalid: true
	});
	$("#CgTables_form").validate({
     });
    //实现移上提示
    $('[data-toggle=tooltip]').tooltip({container:'body'});
     //复选框的同步,复选框改变时把值放入隐藏域，以能够提交两种值
    $('.checkbox-for').change(function(){
		var bindtxt=$("#"+$(this).attr("for"));
		if($(this).is(':checked')){
			bindtxt.val($(this).attr("name").split(",")[0]);
		}else{
			bindtxt.val($(this).attr("name").split(",")[1]);
		}
	});
	//当隐藏域值被改变时，同时修改复选框
	$('.hidcheckbox').change(function(){
		var bindcheckbox=$(this).next();
		if($(this).val()==bindcheckbox.attr("name").split(",")[0]){
			bindcheckbox.prop("checked",true);
		}else{
			bindcheckbox.prop("checked",false);
		}
	});
	$("#is_tree_ckeckbox").change(function(){
		console.log($(this));
		if($(this).is(':checked')){
			$("#parent_id_column").removeAttr("disabled").rules("add", { required: true, messages: { required: "必填"} });
		}else{
			$("#parent_id_column").attr("disabled","disabled").rules('remove','required');
			$("#parent_id_column").closest('.form-group').find(".help-block").remove();
		}
	});
	//日期选择:
	$('.date-picker').datetimepicker({
		language:  'zh-CN',
        weekStart: 1,
        todayBtn:  1,
		autoclose: 1,
		todayHighlight: 1,
		startView: 2,
		minView: 2,
		forceParse: 0,
		format:"yyyy-mm-dd",
		todayHighlight:true
    }).next().on(ace.click_event, function(){
		$(this).prev().focus();
	});

	//日期时间选择:
	$('.datetime-picker').datetimepicker({
		language:  'zh-CN',
        weekStart: 1,
        todayBtn:  1,
		autoclose: 1,
		todayHighlight: 1,
		startView: 2,
		forceParse: 0,
		format:"yyyy-mm-dd HH:mm:ss",
        showMeridian: 1
    }).next().on(ace.click_event, function(){
		$(this).prev().focus();
	});
	
	//时间选择:
	$('.time-picker').datetimepicker({
		language:  'zh-CN',
        weekStart: 1,
        todayBtn:  1,
		autoclose: 1,
		todayHighlight: 1,
		startView: 1,
		minView: 0,
		maxView: 1,
		forceParse: 0
    }).next().on(ace.click_event, function(){
		$(this).prev().focus();
	});
	$('a[data-toggle="tab"]').on('show.bs.tab', function (e) {
		var activeTab = $(e.target).text();
		
		if(activeTab.trim()=="字段规则设置"){
			$("#CgColumnlist").jqGrid('saveRow', lastselCgColumn);
			$.jgrid.gridUnload("CgColumnSettinglist");
			initColumnSetting();
		}else if(activeTab.trim()=="表字段定义"){
			updateColumnData();
		}
	});
});
//获取表单值（序列化）
function getFormSerialize(){
	if($("#CgTables_form").css("display")=="block"){
		if($("#CgTables_form").valid() ){
			return $("#CgTables_form").serialize();//序列化为url字符串
		}
	}
	if($("#CgTables_new").css("display")=="block"){
		if($("#CgTables_new").valid()){
			return $("#CgTables_new").serialize();//序列化为url字符串
		}
	}
}
//返回序列化后的表单json数据
function getFormJson(){
	return $("#CgTables_form").serializeObject();//序列化为url字符串
}
//保存子表数据
function saveSubTable(callback){
	updateColumnData();
	$("#CgColumnlist").jqGrid('saveRow', lastselCgColumn);
	var parasCgColumn = $("#CgColumnlist").getRowData();
	var sortCgColumn=$("#CgColumnlist").jqGrid('getCol','id');
	$("#CgDataAuthoritylist").jqGrid('saveRow', lastselCgDataAuthority);
	var parasCgDataAuthority = $("#CgDataAuthoritylist").getRowData();
	$.when(
		$.ajax({
			type: "post",
			url: "/eapcode.cgcolumnpost.phtml?table_id="+pk_id,
			data: {"_gridData":JSON.stringify(parasCgColumn)}
		}),$.ajax({
			type: "post",
			url: "/eapcode.cgdataauthoritypost.phtml?table_id="+pk_id,
			data: {"_gridData":JSON.stringify(parasCgDataAuthority)}
		}),
	).then(callback);	
}
$("select[name='refer_table_id']").change(function(){
	$.ajax({  
		type:"post",  
		async:false,  
		url:"/eapcode.cgcolumnlist.phtml?viewId=ctrlname&sidx=column_name&table_id_select="+this.val(),  
		success:function(data){ 
			alert(data);
		}
	});
});
//列设置数据更新到列数据中
function updateColumnData(){
	//当设置表格有数据时
	if($("#CgColumnSettinglist").getRowData().length>0){
		$("#CgColumnSettinglist").jqGrid('saveRow', lastselCgColumnSetting);
		var columnSetting=$("#CgColumnSettinglist").getRowData();
		for(var i=0;i<columnSetting.length;i++){
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'multi_value',columnSetting[i].multi_value);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'is_show',columnSetting[i].is_show);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'is_list',columnSetting[i].is_list);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'is_sort',columnSetting[i].is_sort);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'is_query',columnSetting[i].is_query);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'query_type',columnSetting[i].query_type);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'is_input',columnSetting[i].is_input);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'is_null',columnSetting[i].is_null);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'show_type',columnSetting[i].show_type);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'valid_type',columnSetting[i].valid_type);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'input_tooltip',columnSetting[i].input_tooltip);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'dict_code',columnSetting[i].dict_code);
			$("#CgColumnlist").jqGrid('setCell',columnSetting[i].id,'dict_text',columnSetting[i].dict_text);
			//console.log($("#CgColumnlist").jqGrid('getCell',columnSetting[i].id,'multi_value')+"|"+columnSetting[i].multi_value);
		}
	}
}
var lastselCgColumn;
var lastselCgColumnSetting;
var lastselCgDataAuthority;
var lastselgridSubTable;
var lastselsubtable;
//子表初始化
function initSubTable(){
	$(".sub_buttons").css("display","block");
	//定义操作按钮
	$("#CgColumnbtns").append('<button type="button" class="btn btn-success btn-sm" id="CgColumnsort"><i class="ace-icon fa fa-list-ol bigger-115"></i>排序</button> ');
	
	//定义jqgrid表格
	var gridCgColumn = "#CgColumnlist";
	
	$(gridCgColumn).jqGrid({
		url:'/eapcode.cgcolumnlist.phtml?viewId=json&table_id_select='+pk_id,
		datatype: "json",
		width:800,
		height:'auto',
	   	colNames:["ID","表ID","字段名","中文名","主键","数据类型","字段长度","完整类型","JAVA类型","默认值","外键关联表","外键关联表id","外键关联字段","外键模式","字典表名","功能类型","是否显示","是否列表","是否排序","是否查询","查询类型","是否表单","是否空","单值多值","控件类型","校验类型","填写说明","选择范围","选择范围名称","非空","序号"],
	   	colModel:[
			{name:'id',index:'id',width:30,sortable:false,hidden:true,editable:true},
			{name:'table_id',index:'table_id',width:30,sortable:false,hidden:true},
			{name:'column_name',index:'column_name',width:30,sortable:true,editable:true},
			{name:'column_comment',index:'column_comment',width:30,sortable:true,editable:true},
			{name:'is_pk',index:'is_pk',width:20,sortable:false,formatter: "checkbox",formatoptions:{disabled:false},editoptions : {value : "Y:N"},align:'center',editable:true,edittype : "checkbox"},
			{name:'datatype',index:'datatype',width:30,sortable:false,formatter: "select",editoptions : {value : ":;VARCHAR:VARCHAR;CHAR:CHAR;DATETIME:DATETIME;TIMESTAMP:TIMESTAMP;INT:INT;TEXT:TEXT;DECIMAL:DECIMAL;DOUBLE:DOUBLE;FLOAT:FLOAT"},editable:true,edittype : "select"},
			{name:'column_length',index:'column_length',width:30,sortable:false,editable:true},
			{name:'fulltype',index:'fulltype',width:30,sortable:true,hidden:true},
			{name:'java_type',index:'java_type',width:30,sortable:false,hidden:true,editable:true},
			{name:'default_value',index:'default_value',width:30,sortable:false,editable:true},		
            {name:'refer_table',index:'refer_table',width:30,editable:true},
            {name:'refer_table_id',index:'refer_table_id',width:30,editoptions : {
				size: 1,
				dataUrl: '/eapcode.cgtableslist.phtml?viewId=name&sidx=name&component_id_select='+fk_id ,
				dataEvents:[{type:'change',fn:function(e){
					var rowid=e.target.getAttribute("rowid");
					var table_name=e.target.options[e.target.options.selectedIndex].getAttribute("role");
					console.log(e.target.options.selectedIndex);
					console.log(e.target.getAttribute("rowid"));
					console.log(e.target.options[e.target.options.selectedIndex].getAttribute("role"));
					$('input#refer_table').val(e.target.options[e.target.options.selectedIndex].getAttribute("role"));
					$(gridCgColumn).jqGrid("setCell",rowid,'refer_table','dsfds');
				 }}]
                },editable:true,edittype : "select"},
            
			{name:'refer_column',index:'refer_column',width:30,editable:true},
			{name:'refer_type',index:'refer_type',width:30,formatter: "select",editoptions : {value : ":;sub:一对多子表级联删除;relation:关联表，可级联删除对应;dict:字典表对应，不级联删除;o2o:一对一级联删除"},editable:true,edittype : "select"},
			{name:'dict_table',index:'dict_table',width:30,sortable:false,editable:true},
			{name:'auto_type',index:'auto_type',width:30,formatter: "select",editoptions : {value : ":;mem_id:操作人id(仅增加);mem_name:操作人登录名(仅增加);staff_department:职员部门(仅增加);staff_name:职员姓名(仅增加);staff_org:职员公司(仅增加);mem_org_id:操作人公司(仅增加);update_datetime:自动更新时间(仅增加);position:当前位置(仅增加);ip:ip地址(仅增加);a_mem_id:操作人id(增改);a_mem_name:操作人登录名(增改);a_staff_department:职员部门(增改);a_staff_name:职员姓名(增改);a_staff_org:职员公司(增改);a_mem_org_id:操作人公司(增改);a_update_datetime:自动更新时间(增改);a_position:当前位置(增改);a_ip:ip地址(增改)"},editable:true,edittype : "select"},
			{name:'is_show',index:'is_show',width:30,hidden:true},
			{name:'is_list',index:'is_list',width:30,hidden:true},
			{name:'is_sort',index:'is_sort',width:30,hidden:true},
			{name:'is_query',index:'is_query',width:30,hidden:true},
			{name:'query_type',index:'query_type',width:30,hidden:true},
			{name:'is_input',index:'is_input',width:30,hidden:true},
			{name:'is_null',index:'is_null',width:30,hidden:true},
			{name:'multi_value',index:'multi_value',width:30,hidden:true},
			{name:'show_type',index:'show_type',width:30,hidden:true},
			{name:'valid_type',index:'valid_type',width:30,hidden:true},
			{name:'input_tooltip',index:'input_tooltip',width:30,hidden:true},
			{name:'dict_code',index:'dict_code',width:30,hidden:true},
			{name:'dict_text',index:'dict_text',width:30,hidden:true},
			{name:'not_null',index:'not_null',width:20,sortable:false,formatter: "checkbox",formatoptions:{disabled:false},editoptions : {value : "Y:N"},align:'center',editable:true,edittype : "checkbox"},
			{name:'order_num',index:'order_num',width:30,hidden:true}],
	   	rowNum:1000,
	   	autowidth: true,
	   	//rowList:[10,20,30],
	   	//pager: '#CgColumnpager',
	   	editurl:'clientArray',
	   	loadonce:true,
	   	sortname: 'order_num',
	    viewrecords: true,
	    sortorder: "asc",
	    caption:"表字段定义列表",
	    //rownumbers:true,显示复选框时，通常不再显示行号
	    multiselect: true,//如果是单选，这里注释
	    //multikey: "ctrlKey",
	    multiboxonly: true,
	    beforeSelectRow: function (){  
			//如果是单选，去掉这里注释$(gridCgColumn).jqGrid('resetSelection');  
			//return(true);  
		},
		loadComplete : function() {
			//var table = this;
			updatePagerIcons(this);
			var columnnames=$(gridCgColumn).jqGrid("getCol","column_name");
			var columncomments=$(gridCgColumn).jqGrid("getCol","column_comment");
			for(var i=0;i<columnnames.length;i++){
				var selected="";
				if(columnnames[i]==$("#default_sort_hid").val())
					selected=" selected";
				$("#default_sort").append("<option value='"+columnnames[i]+"'"+selected+">"+columnnames[i]+"-"+columncomments[i]+"</option>");
				selected="";
				if(columnnames[i]==$("#name_column_hid").val())
					selected=" selected";
				$("#name_column").append("<option value='"+columnnames[i]+"'"+selected+">"+columnnames[i]+"-"+columncomments[i]+"</option>");
				selected="";
				if(columnnames[i]==$("#parent_id_column_hid").val())
					selected=" selected";
				$("#parent_id_column").append("<option value='"+columnnames[i]+"'"+selected+">"+columnnames[i]+"-"+columncomments[i]+"</option>");
				selected="";
				if(columnnames[i]==$("#editable_sort_hid").val())
					selected=" selected";
				$("#editable_sort").append("<option value='"+columnnames[i]+"'"+selected+">"+columnnames[i]+"-"+columncomments[i]+"</option>");
			}
			
		},
        onSelectRow : function(id) {
          if (id && id !== lastselCgColumn) {
            $(gridCgColumn).jqGrid('saveRow', lastselCgColumn);
            $(gridCgColumn).jqGrid('editRow', id, true);
            lastselCgColumn = id;
            //$("#CgColumnSettinglist").jqGrid("updateGridRows",$("#CgColumnlist").getRowData());
            //$("#CgColumnSettinglist").jqGrid("setRowData",lastselCgColumn,$("#CgColumnlist").getRowData()[lastselCgColumn]);
            //initColumnSetting();
            //console.log( $(gridCgColumn).jqGrid('getCell', lastselCgColumn,'is_show'));
          }
        }
        
	    
	});
	//$(gridCgColumn).jqGrid('navGrid','#CgColumnpager',{add:false,search:false,del:false,edit:false,refresh: true,refreshicon : 'ace-icon fa fa-refresh green'});

	//实现行拖拽 
	$("#CgColumnsort").change(function(){
		if($(this).is(":checked")){
			$(gridCgColumn).jqGrid('sortableRows', {  
				items : '.jqgrow:not(.unsortable)'  
			});
		}else{
			$("#CgColumnlist tbody").sortable("destroy");
		}
	});
	
    
    //增加行
	$("#CgColumnadd").click(function(){
		var ids = $(gridCgColumn).jqGrid('getDataIDs');
		var newrowid = ids.length+1;
		var dataRow = {"id":"_"+newrowid,"table_id":pk_id+"","column_name":"","column_comment":"","is_pk":"N","datatype":"","column_length":"","fulltype":"","java_type":"","default_value":"","refer_table":"","refer_column":"","refer_type":"","dict_table":"","auto_type":"","is_show":"Y","is_list":"Y","is_sort":"","is_query":"","query_type":"","is_input":"","is_null":"Y","multi_value":"","show_type":"input","valid_type":"","input_tooltip":"","dict_code":"","dict_text":"","not_null":"","order_num":""};
		$(gridCgColumn).jqGrid("addRowData", newrowid, dataRow, "first");
		
	});
    //删除行
	$("#CgColumndelete").click(function(){
		var id = $(gridCgColumn).jqGrid('getGridParam','selrow');
		if (id) { 
			$(gridCgColumn).jqGrid("delRowData", id);
		}
	});

	
	
	
	//定义jqgrid表格
	var gridCgDataAuthority = "#CgDataAuthoritylist";
	
	$(gridCgDataAuthority).jqGrid({
		url:'/eapcode.cgdataauthoritylist.phtml?viewId=json&table_id_select='+pk_id,
		datatype: "json",
		width:800,
		height:'auto',
	   	colNames:["ID","控制类型","对应字段","比较符","用户属性","表ID"],
	   	colModel:[
			{name:'id',index:'id',width:30,sortable:false,hidden:true},
			{name:'console_type',index:'console_type',width:30,formatter: "select",editoptions : {value : ":;all:全部(查改删);query:查询;modify:修改和删除"},editable:true,edittype : "select"},
			{name:'column_name',index:'column_name',width:30,editoptions : {
				size: 1,
				dataUrl: '/eapcode.cgcolumnlist.phtml?viewId=ctrlname&sidx=column_name&table_id_select='+pk_id
                },editable:true,edittype : "select"},
			{name:'conditions',index:'conditions',width:30,formatter: "select",editoptions : {value : ":;equal:等于;in:包括"},editable:true,edittype : "select"},
			{name:'user_attribute',index:'user_attribute',width:30,formatter: "select",editoptions : {value : ":;mem_id:mem_id;mem_name:登录名(mem_name);staff_name:职员姓名;staff_department:职员部门;staff_org:职员公司;mem_org_id:用户所属机构id"},editable:true,edittype : "select"},		
			{name:'table_id',index:'table_id',width:30,sortable:false,hidden:true}],
	   	rowNum:1000,
	   	autowidth: true,
	   	editurl:'clientArray',
	   	loadonce:true,
	   	sortname: 'console_type',
	    viewrecords: true,
	    sortorder: "asc",
	    caption:"数据权限定义列表",
	    //rownumbers:true,显示复选框时，通常不再显示行号
	    multiselect: true,//如果是单选，这里注释
	    //multikey: "ctrlKey",
	    multiboxonly: true,
	    beforeSelectRow: function (){  
			//如果是单选，去掉这里注释$(gridCgDataAuthority).jqGrid('resetSelection');  
			//return(true);  
		},
		loadComplete : function() {
			//var table = this;
			updatePagerIcons(this);
		},
        onSelectRow : function(id,s,e) {
          if (id && id !== lastselCgDataAuthority) {
            $(gridCgDataAuthority).jqGrid('saveRow', lastselCgDataAuthority);
            $(gridCgDataAuthority).jqGrid('editRow', id, true);
            lastselCgDataAuthority = id;
            
          }
        }
        
	    
	});

    //增加行
	$("#CgDataAuthorityadd").click(function(){
		var ids = $(gridCgDataAuthority).jqGrid('getDataIDs');
		var rowid = ids.length+1;
		var dataRow = {"id":"_"+rowid,"console_type":"","column_name":"","conditions":"","user_attribute":"","table_id":pk_id+""};
		$(gridCgDataAuthority).jqGrid("addRowData", rowid, dataRow, "first");
		
	});
    //删除行
	$("#CgDataAuthoritydelete").click(function(){
		var id = $(gridCgDataAuthority).jqGrid('getGridParam','selrow');
		if (id) { 
			$(gridCgDataAuthority).jqGrid("delRowData", id);
		}
	});
	//定义jqgrid表格
	var gridSubTable = "#subtablelist";
	console.log(CgTablesData);
	$(gridSubTable).jqGrid({
		url:'/eapcode.cgreferlist.phtml?viewId=json&table_id_select='+pk_id,
		datatype: "json",
		width:800,
		height:'auto',
	   	colNames:["ID","主表id","主表字段id","主表字段名","子表id","子表表名","子表名称","子表字段id","子表字段名","关联模式","外键规则"],
	   	colModel:[
			{name:'id',index:'id',width:30,sortable:false,hidden:true,editable:true},
			{name:'main_table_id',index:'main_table_id',width:30,hidden:true},
			{name:'main_column_id',index:'main_column_id',width:30,hidden:true},
			{name:'main_column_name',index:'main_column_name',width:30,editoptions : {
				size: 1,
				dataUrl: '/eapcode.cgcolumnlist.phtml?viewId=ctrlname&sidx=order_num&table_id_select='+pk_id ,
				dataEvents:[{type:'change',fn:function(e){
					var rowid=e.target.getAttribute("rowid");
					var column_id=e.target.options[e.target.options.selectedIndex].getAttribute("id");
					$(gridSubTable).jqGrid("setCell",rowid,'main_column_id',column_id);
				 }}]
                },editable:true,edittype : "select"},
			{name:'sub_table_id',index:'sub_table_id',width:30,hidden:true},
			{name:'sub_table_name',index:'sub_table_name',width:30,editoptions : {
				size: 1,
				dataUrl: '/eapcode.cgtableslist.phtml?viewId=name&sidx=name&component_id_select='+fk_id ,
				dataEvents:[{type:'change',fn:function(e){
					var rowid=e.target.getAttribute("rowid");
					var table_id=e.target.options[e.target.options.selectedIndex].getAttribute("id");
					var table_desc=e.target.options[e.target.options.selectedIndex].getAttribute("name");
					$(gridSubTable).jqGrid("setCell",rowid,'sub_table_id',table_id);
					$(gridSubTable).jqGrid("setCell",rowid,'sub_table_desc',table_desc);
				 }}]
                },editable:true,edittype : "select"},
            {name:'sub_table_desc',index:'sub_table_desc',width:30},
			{name:'sub_column_id',index:'sub_column_id',width:30,hidden:true},
			{name:'sub_column_name',index:'sub_column_name',width:30, editoptions:{custom_element: myelem, custom_value:myvalue},editable:true,edittype : "custom"},
			{name:'refer_type',index:'refer_type',width:30,formatter: "select",editoptions : {value : ":;sub:一对多子表级联删除;relation:关联表，可级联删除对应;dict:字典表对应，不级联删除;o2o:一对一级联删除"},editable:true,edittype : "select"},
			{name:'db_fk_type',index:'db_fk_type',width:30,editable:true}],
		autowidth: true,
		caption:"子表列表",	
		editurl:'clientArray',
	   	loadonce:true,
		rownumbers:true,
		loadComplete : function() {
			updatePagerIcons(this);
		},
        onSelectRow : function(id) {
          if (id && id !== lastselsubtable) {
            $(gridSubTable).jqGrid('saveRow', lastselsubtable);
            $(gridSubTable).jqGrid('editRow', id, true);
            lastselsubtable = id;
          }
        }
    });
    function myelem(value, options) {//生成2级联动的select对象方法
         //options对象为colModel配置中的editoptinos对象
         var rowid = options.id.split('_')[0]; //获取此行数据id，以便调用getRowData方法获取数据行
         var rec = $(gridSubTable).jqGrid('getRowData', rowid); //获取此行对应的数据
         var url = '/eapcode.cgcolumnlist.phtml?viewId=ctrlname&sidx=order_num&table_id_select=' + rec.sub_table_id; //获取加载select的url配置，并且加上记录中的表id
         //获取联动select数据的ajax需要设置为同步，异步要处理的步骤比较多，如ajax未加载完又点击了其他单元格之类的，要还原之前的编辑状态
         var s = '<select><option value="">请先选择子表</option></select>';
         $.ajax({
             async: false,
             url: url,
             dataType: 'html',
             success: function (data) {
                 s = data;
             },
             error: function (xhr) { ealert('加载子表字段出错！'); }
         });

         s = $(s);
         //s.find('option[value=' + rec.cityid + ']').attr('selected', true);
         return s;
     }
     function myvalue(elem, operation, value) {
     	console.log(operation+" "+value);
         if (operation === 'get') {
             var rowid = elem.attr('id').split('_')[0]; //获取此行数据id，以便调用getRowData方法获取数据行
             console.log(elem.val());
             //$('#grid').jqGrid('setRowData', rowid, { cityid: elem.val() }); //需要同时更新此数据行中的cityid
             return elem.find('option:selected').text(); //返回选中的option的text，而不是value
         } else if (operation === 'set') {
             $('input', elem).val(value);
         }
     }
	$(window).on('resize.jqGrid', function () {
		$(gridCgDataAuthority).jqGrid( 'setGridWidth', parent_column.width());
		$(gridCgColumn).jqGrid( 'setGridWidth', parent_column.width());
		$(gridSubTable).jqGrid( 'setGridWidth', parent_column.width());
    })
    $(window).triggerHandler('resize.jqGrid');
}
function initColumnSetting(){
	//定义jqgrid表格
	var gridCgColumnSetting = "#CgColumnSettinglist";
	console.log($("#CgColumnlist").getRowData());
	$(gridCgColumnSetting).jqGrid({
		datatype: "local",
		data:$("#CgColumnlist").getRowData(),
		width:800,
		height:'auto',
	   	colNames:["ID","表ID","字段名","中文名","是否主键","数据类型","字段长度","完整类型","JAVA类型","默认值","外键关联表","外键关联表id","外键关联字段","外键模式","字典表名","功能类型","显示","列表","排序","查询","查询类型","表单","可空","单值多值","控件类型","校验类型","填写说明","选择范围","选择范围名称","非空","序号"],
	   	colModel:[
			{name:'id',index:'id',width:30,sortable:false,hidden:true,editable:true},
			{name:'table_id',index:'table_id',width:30,sortable:false,hidden:true},
			{name:'column_name',index:'column_name',width:30},
			{name:'column_comment',index:'column_comment',width:30},
			{name:'is_pk',index:'is_pk',width:30,hidden:true},
			{name:'datatype',index:'datatype',width:30,hidden:true},
			{name:'column_length',index:'column_length',width:30,hidden:true},
			{name:'fulltype',index:'fulltype',width:30,hidden:true},
			{name:'java_type',index:'java_type',width:30,hidden:true},
			{name:'default_value',index:'default_value',width:30,hidden:true},
			{name:'refer_table',index:'refer_table',width:30,hidden:true},
			{name:'refer_table_id',index:'refer_table_id',width:30,sortable:false,hidden:true},
			{name:'refer_column',index:'refer_column',width:30,hidden:true},
			{name:'refer_type',index:'refer_type',width:30,hidden:true},
			{name:'dict_table',index:'dict_table',width:30,hidden:true},
			{name:'auto_type',index:'auto_type',width:30,hidden:true},
			{name:'is_show',index:'is_show',width:20,formatter: "checkbox",formatoptions:{disabled:false},editoptions : {value : "Y:N"},align:'center',editable:true,edittype : "checkbox"},
			{name:'is_list',index:'is_list',width:20,formatter: "checkbox",formatoptions:{disabled:false},editoptions : {value : "Y:N"},align:'center',editable:true,edittype : "checkbox"},
			{name:'is_sort',index:'is_sort',width:20,formatter: "checkbox",formatoptions:{disabled:false},editoptions : {value : "Y:N"},align:'center',editable:true,edittype : "checkbox"},
			{name:'is_query',index:'is_query',width:20,formatter: "checkbox",formatoptions:{disabled:false},editoptions : {value : "Y:N"},align:'center',editable:true,edittype : "checkbox"},
			{name:'query_type',index:'query_type',width:30,sortable:false,formatter: "select",editoptions : {value : ":;equal:相等;like:模糊查询;range:范围"},editable:true,edittype : "select"},
			{name:'is_input',index:'is_input',width:20,formatter: "checkbox",formatoptions:{disabled:false},editoptions : {value : "Y:N"},align:'center',editable:true,edittype : "checkbox"},
			{name:'is_null',index:'is_null',width:20,formatter: "checkbox",formatoptions:{disabled:false},editoptions : {value : "Y:N"},align:'center',editable:true,edittype : "checkbox"},
			{name:'multi_value',index:'multi_value',width:30,formatter: "select",editoptions : {value : ":;single:单值;comma:多值半角逗号分隔;semicolon:多值半角分号分隔"},editable:true,edittype : "select"},
			{name:'show_type',index:'show_type',width:30,formatter: "select",editoptions : {value : ":;date:日期;datetime:日期时间;time:时间;input:输入域;password:密码域;textarea:文本区;editor:编辑器;checkbox:复选框;switch:复选开关;file:文件上传;image:图片上传;select:下拉选择框;radio:单选框;multiselect:多选复选框"},editable:true,edittype : "select"},
			{name:'valid_type',index:'valid_type',width:30,sortable:false,formatter: "select",editoptions : {value : ":;digits:整数;number:数字;dateISO:日期;datetime:日期时间;post:邮政编码;email:邮箱;url:url;creditcard:信用卡号;idcard:中国身份证;mobilephone:手机号;tel:电话;id:id(英文开头，字母数字和_);chinese:汉字;string:任意字符不换行;text:任意文本"},editable:true,edittype : "select"},
			{name:'input_tooltip',index:'input_tooltip',width:30,sortable:false,editable:true},
			{name:'dict_code',index:'dict_code',width:70,sortable:false,editable:true},
			{name:'dict_text',index:'dict_text',width:70,sortable:false,editable:true},
			{name:'not_null',index:'not_null',width:30,sortable:false,hidden:true},
			{name:'order_num',index:'order_num',width:30,hidden:true}],
	   	rowNum:1000,
	   	autowidth: true,
	   	//editurl:'clientArray',
	   	//loadonce:true,
	   	//sortname: 'order_num',
	    viewrecords: true,
	    //sortorder: "asc",
	    caption:"表字段定义列表",
	    //multiselect: true,//如果是单选，这里注释
	    //multiboxonly: true,
	    rownumbers:true,
		loadComplete : function() {
			updatePagerIcons(this);
		},
        onSelectRow : function(id) {
          if (id && id !== lastselCgColumnSetting) {
            $(gridCgColumnSetting).jqGrid('saveRow', lastselCgColumnSetting);
            $(gridCgColumnSetting).jqGrid('editRow', id, true);
            lastselCgColumnSetting = id;
          }
        },onCellSelect:function(rowid,col,value,e){
        	console.log(rowid+" "+col+" "+value);
        	//获得一个根窗口中的对话框对象，common.js中的方法
			/*var editDictDialog=getModalDialog(true);
			//设置对话框中iframe的地址
			editDictDialog.find("iframe:first").attr("src","/common.dictedit.phtml?data="+$(this).val());
			editDictDialog.dialog({
				autoOpen: true,
				height: 430,
				width: 400,
				modal: true,
				title: "<div class='widget-header'><h4 class='smaller' style='margin-top:10px;'><i class='ace-icon fa fa-info-circle'></i> 选择项维护</h4></div>",
				title_html: true,
				buttons:  [{
					text: "保存",
					"class":"btn btn-success",
					click: function() {
						var returnStr=editDictDialog.find("iframe")[0].contentWindow.getData();
						$(gridCgColumnSetting).jqGrid('setCell', rowid, "dict_code",returnStr);
						editDictDialog.dialog("close");
					}
				},{
					text: "取消",
					"class":"btn",
					click: function() {
						editDictDialog.dialog("close");
					}
				}]
			});*/
        	
        }
        
	    
	});
	$(window).on('resize.jqGrid', function () {
		$(gridCgColumnSetting).jqGrid( 'setGridWidth', parent_column.width());
    })
    $(window).triggerHandler('resize.jqGrid');
}

</script>


<div class="row" style="padding:5px">
<div class="tabbable">
	<ul class="nav nav-tabs" id="myTab">
		<li class="active">
			<a data-toggle="tab" href="#home">
				<i class="green ace-icon fa fa-home bigger-120"></i>
				表基本属性
			</a>
		</li>
		<li>
			<a data-toggle="tab" href="#CgColumntab">
				表字段定义
			</a>
		</li>
		<li>
			<a data-toggle="tab" href="#CgColumnSettingtab">
				字段规则设置
			</a>
		</li>
		<li>
			<a data-toggle="tab" href="#CgDataAuthoritytab">
				数据权限定义
			</a>
		</li>
		<li>
			<a data-toggle="tab" href="#subtabletab">
				子表模式
			</a>
		</li>
	</ul>
	<div class="tab-content" style="height:500px">
		<div id="home" class="tab-pane fade in active">
		
	<form class="form-horizontal" role="form" method="post" id="CgTables_form">
	<input type="hidden" name="id" id="id" value=""/><input type="hidden" name="component_id" id="component_id_fk"/>
	<div style="text-align:right" id="newtablebtn"><a class="btn"  id="handcreate">在线手工建表</a>&nbsp;<a class="btn btn-primary"  id="sqlcreate">sql语句建表</a></div>
	<div id="CgTables_new" style="display:none">
		
		<div class="form-group">
			<label for="name" class="col-sm-2 col-xs-2 control-label">建表sql语句</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<div class="form-group"><input type="radio" name="dbtype" value="mysql" checked="true">Mysql <input type="radio" name="dbtype" value="oracle">Oracle</div>
					<textarea type="text" class="form-control"  id="sql" rows="8" required name="sql" placeholder="请输入建表的sql语句"></textarea>
				</div>
			</div>
		</div>
	</div>
	<div id="CgTables_form_div">
	<div  class="col-sm-6 col-xs-6">

		<div class="form-group">
			<label for="name" class="col-sm-3 col-xs-3 control-label">表名</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<input type="text" class="form-control" id="name" required name="name" placeholder="请输入表名">
				</div>
			</div>
		</div>
	

		<div class="form-group">
			<label for="table_comment" class="col-sm-3 col-xs-3 control-label">表中文名</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<input type="text" class="form-control"  id="table_comment" data-toggle="tooltip" title="输入表的中文名，如“订单表”" data-placement="bottom" required name="table_comment" placeholder="请输入表中文名，如“订单”表">
				</div>
			</div>
		</div>
	
		<div class="form-group">
			<label for="table_desc" class="col-sm-3 col-xs-3 control-label">表实体名</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<input type="text" class="form-control"  id="table_desc"  data-toggle="tooltip" title="体现数据集的业务含义，如“订单”" data-placement="bottom" name="table_desc" placeholder="请输入表实体名，体现表的业务含义，如“订单”">
				</div>
			</div>
		</div>
		<div class="form-group">
			<label for="java_name" class="col-sm-3 col-xs-3 control-label">JAVA名</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<input type="text" class="form-control"  id="java_name" name="java_name" data-toggle="tooltip" title="默认根据表名自动生成，可修改，即javaBean的类名" data-placement="bottom" placeholder="请输入JAVA类名，默认按表名生成">
				</div>
			</div>
		</div>
	

		<div class="form-group">
			<label for="table_type" class="col-sm-3 col-xs-3 control-label">表类型</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<select id="table_type"  name="table_type">
						<option value="">请选择...</option>
						<option value="main" >主表</option>
						<option value="sub" >从表</option>
					</select><span class="lbl">&nbsp;&nbsp;主表有单独入口</span>
				</div>
			</div>
		</div>
	


		<div class="form-group">
			<label for="key_type" class="col-sm-3 col-xs-3 control-label">主键策略</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<select id="key_type"  name="key_type">
						<option value="">请选择...</option>
						<option value="uuid" >32位UUID</option>
						<option value="uuid19" >19位uuid</option>
						<option value="sequence" >最大号表</option>
					</select><span class="lbl">&nbsp;&nbsp;</span>
				</div>
			</div>
		</div>
	

		
	


		<div class="form-group">
			<label for="is_pagination" class="col-sm-3 col-xs-3 control-label">是否分页</label>
			<div class="col-sm-9 col-xs-9">
				<label>
					<input type="hidden" class="hidcheckbox" id="is_pagination" name="is_pagination"><input for="is_pagination" name="Y,N" class="ace  checkbox-for ace-switch" type="checkbox">
					<span class="lbl">&nbsp;&nbsp;</span>
				</label>
			</div>
		</div>
	

		<div class="form-group">
			<label for="is_tree" class="col-sm-3 col-xs-3 control-label">是否树</label>
			<div class="col-sm-9 col-xs-9">
				<label>
					<input type="hidden" class="hidcheckbox" id="is_tree" name="is_tree"><input for="is_tree"  id="is_tree_ckeckbox" name="Y,N" class="ace  checkbox-for ace-switch" type="checkbox">
					<span class="lbl">&nbsp;&nbsp;</span>
				</label>
			</div>
		</div>
		<div class="form-group">
			<label for="parent_id_column" class="col-sm-3 col-xs-3 control-label">树形父ID属性</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<input type="hidden"  id="parent_id_column_hid">
					<select class="form-control"  id="parent_id_column" disabled="disabled" name="parent_id_column" placeholder="请输入默认排序字段">
						<option value="">请选择...</option>
					</select>
				</div>
			</div>
		</div>
	</div>
	<div  class="col-sm-6 col-xs-6">
		<div class="form-group">
			<label for="module_id" class="col-sm-3 col-xs-3 control-label">表前缀</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<input type="text" class="form-control"  id="table_prefix" name="table_prefix" placeholder="请输入表前缀，前缀将去掉作为java名">
				</div>
			</div>
		</div>
		<div class="form-group">
			<label for="edit_mode" class="col-sm-3 col-xs-3 control-label">编辑模式</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<select id="edit_mode"  name="edit_mode">
						<option value="">请选择...</option>
						<option value="skip" >页面跳转</option>
						<option value="dialog" >对话框</option>
						<option value="lineedit" >行编辑</option>
					</select><span class="lbl">&nbsp;&nbsp;</span>
				</div>
			</div>
		</div>
	

		<div class="form-group">
			<label for="form_mode" class="col-sm-3 col-xs-3 control-label">表单模式</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<select id="form_mode"  name="form_mode">
						<option value="">请选择...</option>
						<option value="inline" >直排模式</option>
						<option value="tab" >tab方式</option>
					</select><span class="lbl">&nbsp;&nbsp;</span>
				</div>
			</div>
		</div>
	


		<div class="form-group">
			<label for="module_id" class="col-sm-3 col-xs-3 control-label">模块ID</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<input type="text" class="form-control"  id="module_id" name="module_id" placeholder="请输入模块ID">
				</div>
			</div>
		</div>
	
		<div class="form-group">
			<label for="name_column" class="col-sm-3 col-xs-3 control-label">表意字段</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<input type="hidden"  id="name_column_hid">
					<select class="form-control"  id="name_column" name="name_column" data-toggle="tooltip" title="即表达该数据含义名称的字段" data-placement="bottom" placeholder="请选择表意字段">
						<option value="">请选择...</option>
					</select>
				</div>
			</div>
		</div>
		<div class="form-group">
			<label for="default_sort" class="col-sm-3 col-xs-3 control-label">默认排序字段</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<input id="default_sort_hid" type="hidden">
					<select class="form-control"  id="default_sort" name="default_sort" placeholder="请输入默认排序字段">
						<option value="">请选择...</option>
					</select>
				</div>
			</div>
		</div>
	

		<div class="form-group">
			<label for="default_order" class="col-sm-3 col-xs-3 control-label">默认排序</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">
					<select id="default_order"  name="default_order">
						<option value="">请选择...</option>
						<option value="asc" >升序</option>
						<option value="desc" >降序</option>
					</select><span class="lbl">&nbsp;&nbsp;</span>
				</div>
			</div>
		</div>
	

		<div class="form-group">
			<label for="editable_sort" class="col-sm-3 col-xs-3 control-label">可修改顺序字段</label>
			<div class="col-sm-9 col-xs-9">
				<div class="clearfix">

					<input type="hidden"  id="editable_sort_hid">
					<select class="form-control"  id="editable_sort" name="editable_sort" placeholder="请输入可修改顺序字段">
						<option value="">请选择...</option>
					</select>
				</div>
			</div>
		</div>
	

		<div class="form-group">
			<label for="is_data_authority" class="col-sm-3 col-xs-3 control-label">数据权限控制</label>
			<div class="col-sm-9 col-xs-9">
				<label>
					<input type="hidden" class="hidcheckbox" id="is_data_authority" name="is_data_authority"><input for="is_data_authority" name="Y,N" class="ace  checkbox-for ace-switch" type="checkbox">
					<span class="lbl">&nbsp;&nbsp;</span>
				</label>
			</div>
		</div>
	</div>
	</div>
</form>
</div>

<div id="CgColumntab" class="tab-pane fade">
	<div class="row sub_buttons">
		<div class="col-sm-5" id="CgColumnmsg"></div>
		<div class="col-sm-7 right" style="text-align:right;">
			<label class="inline">
				<small class="muted smaller-90">拖动排序</small>
				<input  id="CgColumnsort" type="checkbox" class="ace ace-switch ace-switch-5">
				<span class="lbl middle"></span>
			</label>
			<button type="button" class="btn btn-success btn-sm" id="CgColumnadd"><i class="ace-icon fa fa-plus bigger-115"></i>增加</button>
			
			<button type="button" class="btn btn-success btn-sm" id="CgColumndelete"><i class="ace-icon fa fa-trash-o bigger-115"></i>删除</button>
			
						
		</div>
	</div>
	
	<table id="CgColumnlist"></table>
</div>
<div id="CgColumnSettingtab" class="tab-pane fade">	
	<table id="CgColumnSettinglist"></table>
</div>
<div id="CgDataAuthoritytab" class="tab-pane fade">
	<div class="row sub_buttons">
		<div class="col-sm-5" id="CgDataAuthoritymsg"></div>
		<div class="col-sm-7 right" style="text-align:right;">
			
			<button type="button" class="btn btn-success btn-sm" id="CgDataAuthorityadd"><i class="ace-icon fa fa-plus bigger-115"></i>增加</button>
			
			<button type="button" class="btn btn-success btn-sm" id="CgDataAuthoritydelete"><i class="ace-icon fa fa-trash-o bigger-115"></i>删除</button>
			
						
		</div>
	</div>
	
	<table id="CgDataAuthoritylist"></table>
</div>
<div id="subtabletab" class="tab-pane fade">
	仅显示当前表的子表，如需添加子表请在要添加的子表维护中对应字段设置外键关联到当前表，同时设置外键关联方式。
	<table id="subtablelist"></table>
</div>
</div>
</div>