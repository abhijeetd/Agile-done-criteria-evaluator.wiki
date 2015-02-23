The page walks you through the implementation details of the tool. to learn more about the tool visit https://github.com/abhijeetd/Agile-done-criteria-evaluator

**Note:** The tool is based on **[Pluggable service framework](https://github.com/abhijeetd/Pluggable-service-framework)**

### Logical view
![Alt text](https://github.com/abhijeetd/Agile-done-criteria-evaluator/blob/master/DoneEvaluator/DoneEvaluator/Documentation/ServiceCenter-logicalview.png?raw=true "Logical view of DONE criteria evaluation tool")

As shown in the above figure, the tool consist of 3 main components

1. **Data provider**: pull data from any tracking tools like TFS, Rally, etc 
1. **Analysis service**: one or more analysers based on your project specific [DONE criteria] (http://guide.agilealliance.org/guide/definition-of-done.html)
1. **Notification service**: push analysed results to custom listeners like emails, or to some 3rd party system that stores daily analysis report and further process it to discover trends, etc.

The tool is designed on the pluggable architecture principles. Each of the above 3 types of components can be customized to your needs (based on your tools and process) and plugged (configured) into the system.

### XML Configuration
This tool is configured using an XML configuration file. The configuration is easily readable and upgradable while retaining the flexibility to express all configurations.
**Note: An tool can be configured to have only one data provider but multiple analysers and listeners.**

### Implementation details
Note: The tool is build using C#.
The analysers are designed based on [chain of responsibility](http://en.wikipedia.org/wiki/Chain-of-responsibility_pattern) pattern - thus enabling the configuration of one or more custom independent analysers.

To build a data provider derive it from **TimeLogDataProvider** class and implement the **LoadData** method

    public class TFSTimeLogDataProvider : TimeLogDataProvider
    {
    ...
        public override List<TimeLog> LoadData(EvaluationServiceContext context)
        {
        ...
        }
    }

To build a custom analyser, derive it from **TimeLogAnalyzer** class and implement the **Analyze** method

    public class TaskNamingConventionAnalyzer : TimeLogAnalyzer
    {
        public override void Analyze(EvaluationServiceContext context, TimeLog workitem)
        {
        ...
        }
    }

To build a custom analyser, derive it from **NotificationListener** class and implement the **Notify** method

    public class EmailNotificationListener : NotificationListener
    {
        ...
        public override void Notify(NotificationContext context)
        {
        ...
        }
    }