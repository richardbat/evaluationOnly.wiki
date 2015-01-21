Welcome to the evaluationOnly wiki!

What's it all about - well the clue is in the name.   The repo is just for evaluating Github and getting to grips with some of the commands   

Here's a [link](https://github.com/richardbat/evaluationOnly/wiki/Getting-started) to a getting started page

is this code
`and this`

***
a code block

    for(int i = 0; i <3; i++){
    }

    void monitorPushButton(chanend ch2PWM)
    {
        int button,start_time,end_time ;
        int i=0;
       while (1){
        p_32A :> button;
        if ((button &0x01) == 0) {
          i++;
          //printf("Pressed %d\n",(i & 0xff));
          ch2PWM <: (i & 0xff);
        }
        //ch2PWM <: i;
        t4 :> start_time;
        end_time = start_time + 1000000;
        t4 when timerafter(end_time) :> void;
    }
    }
