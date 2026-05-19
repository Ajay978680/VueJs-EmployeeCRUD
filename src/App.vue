<template>
  <div class="container">
    <h1 id="head">EmployeeTable</h1>
    <employee-form @add:employee="addEmployee"/>
    <employee-table :employees="employees" @delete:employee="deleteEmployee"/>
  </div>
 
</template>

<script>
import EmployeeForm from './components/EmployeeForm.vue'
import EmployeeTable from './components/EmployeeTable.vue'


export default {
  name: 'App',
  components: {
    EmployeeTable,
    EmployeeForm
  },
  data(){
    return{
      employees:[]
    }
  },
  mounted(){
    const saved = localStorage.getItem('employees');
    if(saved){
      this.employees = JSON.parse(saved);
    } else {
      this.employees = [
        {
          id:1,
          name:'Ajay',
          email:'ajay@gmail.com'
        },
        {
          id:2,
          name:'bharath',
          email:'bharath@gmail.com'
        },
      ];
      this.saveEmployees();
    }
  },
  methods:{
    addEmployee(employee){
      const lastId = this.employees.length>0 ? this.employees[this.employees.length-1].id : 0;
      const id = lastId+1;
      const newEmployee = {...employee,id:id}
      this.employees = [...this.employees, newEmployee];
      this.saveEmployees();
    },
    saveEmployees(){
      localStorage.setItem('employees', JSON.stringify(this.employees));
    }
  }
}
</script>

<style>
  .container{
    max-width: 680px;
    align-items: center;
  }
</style>
