Welcome to the pythonbox wiki!

```python
>>> import pendulum.pendulum
>>> dt = pendulum.now()
>>> dt 
<Pendulum [2022-04-27T12:48:57.420475-07:00]>
>>> dt.subtract(minutes=30)
<Pendulum [2022-04-27T12:18:57.420475-07:00]>

>>> dt.in_timezone("America/Los_Angeles")
<Pendulum [2022-04-27T12:48:57.420475-07:00]>
>>> dt
<Pendulum [2022-04-27T12:48:57.420475-07:00]>

>>> dt.in_timezone("America/Chicago")
<Pendulum [2022-04-27T14:48:57.420475-05:00]>
>>> dt
<Pendulum [2022-04-27T12:48:57.420475-07:00]>
>>> dt.timestamp()
1651088937.420475


>>> from datetime import datetime
>>> datetime.fromtimestamp(dt.timestamp())
datetime.datetime(2022, 4, 27, 12, 48, 57, 420475)
>>> nd = datetime.fromtimestamp(dt.timestamp())

>>> from datetime import timedelta
>>> nd - timedelta(minutes = 30)
datetime.datetime(2022, 4, 27, 12, 18, 57, 420475)

>>> pd = nd - timedelta(minutes = 30)
>>> pd
datetime.datetime(2022, 4, 27, 12, 18, 57, 420475)
```