## Performance Improvement

AppModel.cs
```C#
        void UpdateThinking(PointObject p)
        {
            p.NextSignalTime = GetAverageTime(p) + SignalInterval;
            p.NextThinkingTime = p.NextSignalTime + ThinkingOffset;
        }

        TimeSpan GetAverageTime(PointObject p)
        {
            var sum = 0L;
            var maxDelta = NeighborsCount / 2;
            for (var i = maxDelta - NeighborsCount + 1; i <= maxDelta; i++)
            {
                var signalTime = Points[(p.Id + i + PointsCount) % PointsCount].SignalTime;
                if (signalTime == TimeSpan.Zero) return p.SignalTime;
                sum += signalTime.Ticks;
            }
            return new TimeSpan((long)((double)sum / NeighborsCount));
        }
```
