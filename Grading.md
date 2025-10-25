The grading feature is static, and needs to be fed audio data in order to work.   
  
In order to feed it audio data, call the grade method from inside a hook like UseEffect or UseCallback. That way every refresh will pass new data to the grader for evaluation. You can then store and manipulate however you want. 

### The Grading Benchmark:

<img width="1007" height="282" alt="image" src="https://github.com/user-attachments/assets/4b5f2fb6-b53c-4e81-9121-baa59908f8ed" />

This is in semitones.
```
if(current > explus3 || current < exmin3)
        {
            grade = 0;
        }else{
            let percent = 0;
            if(current >= explus1){
                percent = this.percent(current, explus1, explus3);
                grade = percent * 50; //you are *at least* one semi sharp. best you can do is 50% up to 3 semitones sharp.
            }
            else if(current >= expected){
                percent = this.percent(current, expected, explus1);
                grade = (percent * 50) + 50; //you are sharp, but not more than a semitone (first case). this smaller distance is measured over the top 50%-100%.
            }
            else if(current <= exmin1){
                percent = this.percent(current, exmin1, exmin3);
                grade = percent * 50; //if you are more than 1 semitone flat (and less than 3) you can only get between 0-50%
            } 
            else if(current > exmin1){
                percent = this.percent(current, expected, exmin1);
                grade = (percent * 50) + 50; // if you are less than 1 semitone flat, your score will be between 50 -100.
            }
        }
        return grade;
```

This is in semitones. 

### Example: 
For the range determination section, I am calling this by changing a state hook called "isListening", inside the hook it calls this function. Every 'frame' takes the grade from that 'frame', adds it to a sum, then divides by 2. so we have a live average. At the end of 5 seconds "listening" is set to false, and this method stops being called. The running average is then used to determine if the pitch should be incremented. I think its set at 70% causes an increment.