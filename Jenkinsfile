@Library('jenkins-shared-library') _ 

def configMap = [

    project: "roboshop",
    component: "payment"

]

// if branch is not equal to main, then run CI pipeline
if ( ! env.BRANCH_NAME.equalsIgnoreCase('main') ){
    pythonEKSPipeline(configMap) // by default it will call, call function inside this pipeline

}

else{
 
 echo "Please follow the PROD process"

}