# topic

## rawRobot/Position/[robot_id]

### Sample
```
{
      "data": {
          "x": "12" ,
          "y": "34" ,
          "Timestamp_nsec":  "219803131",
          "Timestamp": "1596081747" 
      },
      "epoctime": 1596081747224
}
```

## rawRobot/task/[robot_id]

name の内容
```
enum STATUS {
  INITIAL,
  PREPARATION,
  WAITING,
  NAVIGATION,
  OBSTACLE_STOP,
  MANUAL,
  WARNING,
  ERROR,
  LINK_WAITING, //For Shinmei 20sec
  LINKCART, //For Shinmei
  LINK_OFF,
};
```

### Sample
```
{
      "data": {
          "name": "WAITING" ,
          "id": "2" ,
          "Timestamp_nsec":  "219803131",
          "Timestamp": "1596081747" 
      },
      "epoctime": 1596081747224
}
```