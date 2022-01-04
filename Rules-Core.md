​

### An Overview

The [Rules](https://backdropcms.org/project/rules) module allows site administrators to define conditionally executed actions based on occurring event conditions. You can read more about this topic at [Wikipedia's ECA-rules article](http://en.wikipedia.org/wiki/Event_Condition_Action)). This can be a complicated subject at first, but the most important take away message going into it is that Rules opens opportunities for site builders and developers to extend Backdrop in ways not possible before.

### Events

Rules allows you to configure actions to be fired on various events. For example, if a user is creating a new content, the event "Content has been created" occurs. So Rules allows you to react to this event by firing actions. There are a lot of different events available, and contributed modules can even introduce new events.

Events supported by default:

<table><tbody><tr><th>Event</th>
<th>D6</th>
<th>D7</th>
<th>D8</th>
<th>Backdrop</th>
</tr><tr><th>Comment</th>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr><tr><td>After deleting a comment</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>After publishing a comment</td>
<td>✔</td>
<td>✔</td>
<td>tbc</td>
<td>✔</td>
</tr><tr><td>After saving a new comment</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>After saving an updated comment</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>After unpublishing a comment</td>
<td>✔</td>
<td>x</td>
<td>tbc</td>
<td>x</td>
</tr><tr><td>Comment is being viewed</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>Before saving a comment</td>
<td>x</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><th>Nodes</th>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr><tr><td>After deleting content</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>After saving new content</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>After updating existing content</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>Content is going to be saved</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>Content is going to be viewed</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><th>System</th>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr><tr><td>Cron maintenance tasks are performed</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>User is going to view a page</td>
<td>✔</td>
<td>x</td>
<td>tbc</td>
<td>x</td>
</tr><tr><td>Drupal is initializing</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>System log entry is created</td>
<td>x</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><th>Taxonomy (if enabled)</th>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr><tr><td>After saving a new term</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>After updating a term</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>After deleting a term</td>
<td>x</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>Before saving a term</td>
<td>x</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>After deleting a vocabulary</td>
<td>x</td>
<td>✔</td>
<td>tbc</td>
<td>✔</td>
</tr><tr><td>After saving a new vocabulary</td>
<td>x</td>
<td>✔</td>
<td>tbc</td>
<td>✔</td>
</tr><tr><td>After updating an existing vocabulary</td>
<td>x</td>
<td>✔</td>
<td>tbc</td>
<td>✔</td>
</tr><tr><td>Before saving a vocabulary</td>
<td>x</td>
<td>✔</td>
<td>tbc</td>
<td>✔</td>
</tr><tr><th>User</th>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr><tr><td>User account details have been updated</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>User account has been created</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>User has been deleted</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>User has logged in</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>User has logged out</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>User page has been viewed</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr><tr><td>Before saving a user account</td>
<td>x</td>
<td>✔</td>
<td>✔</td>
<td>✔</td>
</tr></tbody></table>

Note: Rules events have nothing to do with calendars. ;)

### Actions

Rules provides various actions, which let you actually do something. Some examples of actions are

-   send an email to a user
-   unpublish content
-   delete a comment
-   ...

So the combination of Events and Actions could read like any of these examples:

-   When "a user has logged in", "send an email to a user".
-   When "content has been viewed", "unpublish content".

Some actions can be configured (eg. what email address to use when sending mails), and some need no configuration (unpublish content). Some simple and configurable actions are provided by the Rules module, and contributed modules may provide further actions.

So let's have a look at how actions & events play together:

![](https://www.drupal.org/files/drupal_EA.png)​

This is an example, that shows how Rules is firing actions. It shows an action, which is configured to be fired on the event "Content has been updated".

Note that there are two different kind of actions: First off there are "backdrop core actions", compatible with the trigger module and also with the Rules module. Then there are Rules-compatible actions, that can be only used with the Rules module, and these are a bit more powerful.

### Conditions

Conditionals allow you to configure actions so that they are only executed if the configured conditions are met.

Again, let's have a look at how conditions interact with actions and events:

![](https://www.drupal.org/files/drupal_ECA.png)​

Here the action is only fired if the content author is different than the acting user and so the condition evaluates to TRUE.

Like actions, Rules provides some configurable conditions and contributed modules may provide further conditions. Rules also supports negating conditions as well as the concept of **condition groups**, which are logical operations like OR and AND.

​
