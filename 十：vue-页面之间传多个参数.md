      
A页面配置要传的参数和路径
     this.$router.push({
	 name: 'createPlate',
	 params: {
	   id: this.selectedTic[selectedTicLength - 1],
	   length: selectedTicLength
	  }
       });

B页面接收参数
      created() {
            const id = this.$route.params.id;
            const topcLength = this.$route.params.length;
            console.log(this.$route,id,'id',topcLength,'topcLength');
        },

最后router.js配置路由信息
     
     {
       path: 'create',
       name: 'createPlate',
       component: () =>
       import('@/views/plate/create'),
       meta: {
        title: '编辑模块',
        noCache: true,
        icon: 'table'
      }
     }
