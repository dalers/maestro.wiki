* [https://github.com/dalers/maestro/wiki/Developer-Information Developer Information]
* [https://github.com/dalers/maestro/wiki/SCC-QSM SCC Quality System Manual]

Maestro''(TM)'' is a web-based application for design, manufacturing and sales teams to manage and share information related to parts, projects, material (simple, serialized, or lot controlled), issues and people. Maestro consolidates "current" information from spreadsheets, shared directories and single-purpose applications in an environment of ''Transparency with Trust''. A complete data set for a well-defined going concern, the fictional Swift Construction Company (SCC), is included with Maestro. Maestro is an open source project, using the permissive business-friendly [http://opensource.org/licenses/BSD-2-Clause BSD 2-Clause License].

Maestro can access part and supplier data from Parts&Vendors''(TM)'', for one-time migration or in regular use for entering "current" data to be managed by Maestro.

This Wiki provides information on the Maestro project, on using Maestro, and on Maestro development. Access the [https://github.com/dalers/maestro/blob/master/README.md Maestro project README] and [https://github.com/dalers/maestro/wiki/SCC-QSM SCC Quality System Manual] for more information.

Maestro functionality is grouped into the following ''modules''.

== Product Lifecycle Management ==
* [https://github.com/dalers/maestro/wiki/Feature-PLM-Specification Specification]
* [https://github.com/dalers/maestro/wiki/Feature-PLM-SCC-Data SCC Data]

A Product Lifecycle Management (PLM) system documents a product for purchasing or manufacturing, including part numbers (with sources for commercial parts), parts lists or bills of materials (BOMs), and related documents (user manuals, drawings, CAD files, assembly and test procedures, etc.). PLM also includes change management or revision control, a formal process for making design or other changes. Rigorous PLM is often a requirement in controlled industries.

== Material Management ==
* [https://github.com/dalers/maestro/wiki/Feature-Material-Management-Specification Specification]
* [https://github.com/dalers/maestro/wiki/Feature-Material-Management-SCC-Data SCC Data]

Material Management deals with the identification and use of physical material. Material items are identified by a number of attributes, including serial number, lot or batch code, part number, quantity, and status (e.g. available for use, in test queue, issued to a project, issued to a parent material item, etc.). Maestro MMS can be used with an existing system, for example to add management and reporting features.

== Document Management ==
* [https://github.com/dalers/maestro/wiki/Feature-Document-Management-Specification Specification]
* [https://github.com/dalers/maestro/wiki/Feature-Document-Management-SCC-Data SCC Data]

Organizations generally have many documents in addition to those specifically related to PLM. A Document Management System, sometimes referred to as Knowledge Base, manages ad hoc information and electronic documents and provides a visible trusted history.

== Project Management ==
* [https://github.com/dalers/maestro/wiki/Feature-Project-Management-Specification Specification]
* [https://github.com/dalers/maestro/wiki/Feature-Project-Management-SCC-Data SCC Data]

Project Management deals with the identification and management of the projects undertaken by an organization. Identification typically includes priority, justification, schedule, and other factors of concern. By managing projects more effectively, project goals are reached sooner and with lower cost.

== Issue Management ==
* [https://github.com/dalers/maestro/wiki/Feature-Issue-Management-Specification Specification]
* [https://github.com/dalers/maestro/wiki/Feature-Issue-Management-SCC-Data SCC Data]

Issue Management is a structure for identifying and managing items of concern. An issues is first recorded when it becomes an item of concern, with additional details added as the issue is investigation and eventually resolved. An Issue Management system provides a well-defined and visible process for managing issues.

Issue management follows a lifecycle, typically including:
* recording issue report, including identifying parts or material involved, describing symptoms and potential impact
* verifying reported issue
* detailed investigation issue
* proposed resolution
* resolution implementation and validation
* closure of issue

Common names for issue management systems include ''Failure Reporting and Corrective Action System'' (FRACAS), and ''Non-Conformance Report'' (NCR) system. 

== Human Resource Management ==
* [https://github.com/dalers/maestro/wiki/Feature-HRM-Specification Feature Specification]
* [https://github.com/dalers/maestro/wiki/Feature-HRM-SCC-Data SCC Data]

A Human Resources Management (HRM) system manages confidential and public information about employees (e.g. contact information, hours and location of work, salary, time spent per project or task, etc.) in the same way that a PLM system manages product information. The Maestro HRM module can augment and eventually replace the common "Employee Master Spreadsheet", providing public information for general reference while maintaining the privacy of confidential information, and avoiding duplication and potential divergence of data when stored in multiple locations.

== Training Management ==
* [https://github.com/dalers/maestro/wiki/Feature-Training-Management-Specification Specification]
* [https://github.com/dalers/maestro/wiki/Feature-Training-Management-SCC-Data SCC Data]

A Training Management system aids organizations to ensure staff have met appropriate or required training necessary for them to carry out their assigned duties. Regulated industries often have training compliance requirements. Maestro Training Management provides automated features for process standardization and overhead reduction, specification of training requirements for single employees and groups of employees, training record reporting, prescribed and self-service registration, training-related notices to users and managers, and on-line training assessment.

== Customer Relationship Management ==
* [https://github.com/dalers/maestro/wiki/Feature-CRM-Specification Specification]
* [https://github.com/dalers/maestro/wiki/Feature-CRM-SCC-Data SCC Data]

Customer Relationship Management (CRM) manages information pertaining to customer relations, and provides shared access to customer information. Maestro CRM provides efficiencies to sales and order management processes, and supports targeted activities such as sales campaigns and customer surveying.


---

Maestro is a trademark of [http://www.dalescott.net Dale Scott]. Parts&Vendors is a trademark of [http://www.trilogydesign.com Trilogy Design].
