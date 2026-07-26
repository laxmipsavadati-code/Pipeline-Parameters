pipeline{
    agent any
    parameter{
        choice(
            name:'ENV',
            choices:['dev','tes','prod'],
            descripation:'select Enviroment'
        )
    }
    stages{
        stage('Print'){
            step{
                echo "selected Enviroment: ${params.ENV}"
            }
        }
    }
}
//String Parameter
pipline{
    agent any
    parameter{
        String(
            name:'laxmi',
            deafult:'parametrs',
            descripation:'Email id'
        )
    }
    stages{
        stage('Print'){
            step{
                echo "this string parameters"
        }

        }
    }
}
//Boolean Parameters
pipline{
    agent any
    parameter{
        booleanParam(
            name:'RUN_TESTS',
            defaultValue: true,
            descripation:'Run test?'
        )
    }
    stages{
        stage('Print'){
            step{
                echo "this boolean parameters"
        }

        }
    }
}
//Password Parameters
pipeline{
    agent any
    parameter{
        password(
            name:'Password',
            choices:'',
            descripation:'Enter passord'
        )
    }
    stages{
        stage('Print'){
            step{
                echo "Password Recived"
            }
        }
    }
}
//txst Parameters
pipeline{
    agent any
    parameter{
                (
            name:'Message',
            defaultValue:'Welcome to Jenkins!',
            descripation:'Enter '
        )
    }
    stages{
        stage('Print'){
            step{
                echo "${params.Message}"
            }
        }
    }
}