<html>
<body>
	<div id="app">
  <input type="text" v-on:keyup="name= $event.target.value">Output:{{ name }}
  <br><br>
  
  <input type="text" v-on:keyup.ctrl.enter="name= $event.target.value">Output:{{ name }}
 
 <form action ="" method="GET" v-on:submit.prevent>
   <input type="submit" value="submit">
 </form>
 </div>

	<script src="https://unpkg.com/vue/dist/vue.js"></script>	
	<script type="text/javaScript">
		new Vue({
el: '#app',
data: { name: ''},
methods: {nameKeyUp: function(event){this.name = event.target.value;}
}

});
	</script>
</body>
</html>
