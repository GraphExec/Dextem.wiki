
# Dextem



## AssemblyProcessor

Processes &lt;assembly&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of AssemblyProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes processing of the current root element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## BaseProcessor

The element processor class from which all concrete element processors derive.



### Constructor(registry)

Assigns the given ProcessorRegistry instance.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

The base Process implementation. This is generally called on return from inside a Process implementation.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The updated StringWriter instance. |
| root | *Unknown type*<br>The processed element. |
| context | *Unknown type*<br>The updated context. |

###### Returns

The updated context.



### Registry

Gets the provided ProcessorRegistry instance.



## DextemConverter

The default Dextem XML-to-Markdown converter.



### Constructor

Creates a new DextemConverter instance.



### Constructor(registry)

Creates a new DextemConverter instance using the given ProcessorRegistry instance.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Convert(stream)

Converts the given Stream to Markdown text.

###### Parameter
| Name | Description |
| ---- | ----------- |
| stream | *System.IO.Stream*<br>The Stream to process. By default, this is expected to be a Stream of the XML documentation file. |

###### Returns

The string representing the resultant Markdown.



## DocumentProcessor

Processes &lt;doc&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of DocumentProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes processing of the current &lt;doc&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## ExceptionProcessor

Processes &lt;exception&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of ExceptionProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes processing of the current &lt;exception&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## IElementProcessor

The interface from which all element processors are derived.



### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

When implemented, executes processing of the current root element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## MemberNameProcessor

Processes the name of &lt;member&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of MemberNameProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes name processing of the current &lt;member&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## MemberProcessor

Processes &lt;member&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of MemberProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes processing of the current &lt;member&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## MembersProcessor

Processes &lt;members&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of MembersProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes processing of the current &lt;members&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## MethodTypeProcessor

Controls name processing of method 'M:' and type 'T:' &lt;member&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of MethodTypeProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes name processing of the curernt method 'M:' or type 'T:' &lt;member&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## ParameterProcessor

Processes &lt;param&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of ParameterProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes processing of the current &lt;param&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## ProcessorRegistry

Provides registration and resolution of IElementProcessors. Inherit from this class to add custom registration.



### Constructor

Creates a new ProcessorRegistry instance.



### Register&lt;TProcessor&gt;(elementName)

Register the provided element processor type to process elements of the given element name.

###### Type Parameters
| Name | Description |
| ---- | ----------- |
| *TProcessor* | The processor type. The registered processor type must inherit IElementProcessor. |
###### Parameter
| Name | Description |
| ---- | ----------- |
| elementName | *System.String*<br>The name of the element which the given processor will process. |


### Resolve(name)

Get the IElementProcessor implementation that is registered to process the given element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| name | *System.Xml.Linq.XName*<br>The name of the element for which to look for a registered processor. |

###### Returns

The IElementProcessor instance. Returns null if a registered processor for the given element is not found.



### Setup

Set up this ProcessorRegistry instance. Override this method in derived classes to set up custom registration.



## RemarksProcessor

Processes &lt;remarks&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of RemarksProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes processing of the current &lt;remarks&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## ReturnsProcessor

Processes &lt;returns&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of ReturnsProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes processing of the current &lt;returns&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## SummaryProcessor

Processes &lt;summary&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of SummaryProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes processing of the current &lt;summary&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## TypeParameterProcessor

Processes &lt;typeparam&gt; nodes. This class cannot be inherited.



### Constructor(registry)

Creates a new instance of TypeParameterProcessor using the given ProcessorRegistry.

###### Parameter
| Name | Description |
| ---- | ----------- |
| registry | *Dextem.ProcessorRegistry*<br>The ProcessorRegistry instance to use. |


### Process(System.IO.StringWriter,System.Xml.Linq.XElement,System.Collections.Generic.Dictionary{System.Xml.Linq.XName,System.String})

Executes processing of the current &lt;typeparam&gt; element.

###### Parameter
| Name | Description |
| ---- | ----------- |
| writer | *Unknown type*<br>The current StringWriter to use. |
| root | *Unknown type*<br>The current root element to process. |
| context | *Unknown type*<br>The current processing context. |

###### Returns

The updated processing context.



## XNodeExtensions

Contains extensions for XNode objects.



### AsXElement(_this)

Casts the current XNode to an XElement node and returns the result.

###### Parameter
| Name | Description |
| ---- | ----------- |
| _this | *System.Xml.Linq.XNode*<br>The current XNode. |

###### Returns

The XElement instance.

