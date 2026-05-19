<template>
    <div id="employee-form">
        <form action="submit" @submit.prevent="handlesubmit()">
            <label>Employee name</label>
            <input type="text" v-model="employee.name" 
            :class="{'has-error':submitting&&invalidName}" 
            @focus="clearStatus"
            @keypress="clearStatus"
            ref="first"
            />

            <label>Employee email</label>
            <input type="text" v-model="employee.email"
            :class="{'has-error':submitting&&invalidEmail}" 
            @focus="clearStatus"
            @keypress="clearStatus"
            >
            
            <p v-if="submitting && error" class="error-message">Fill all the required fields </p>
            <p v-if="success" class="success-message">Employee Created Successful</p>

            <button>Add Employee</button>
        </form>
    </div>
</template>

<script>
export default {
    name:'EmployeeForm',
    emits: ['add:employee'],
    data(){
        return{
            submitting:false,
            success:false,
            error:false,
            employee:{
                name:'',
                email:''
            }
        }
    },
    methods:{
        handlesubmit(){
            this.submitting=true;
            this.clearStatus();

            if(this.invalidName || this.invalidEmail)
            {
                this.error=true;
                return;
            }
            this.$emit('add:employee', this.employee);
            this.$refs.first.focus();
            this.employee={
                name:'',
                email:''
            }

            this.success=true;
            this.error=false;
            this.submitting=false;
        },
        clearStatus(){
            this.success=false;
            this.error = false;
        }
    },
    computed:{
        invalidName(){
            return this.employee.name==='';
        },
        invalidEmail(){
            return this.employee.email==='';
        }
    }
}
</script>

<style scoped>
    form{
        margin-bottom: 2rem;    
    }
    .error-message{
        color: red;
    }
    .success-message{
        color: green;
    }
</style>