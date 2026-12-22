
# 1. Generalization and theoretical contribution

**Which of your findings will still hold, which are already dated, and which change when the actor is an AI agent?**

I think some findings are more durable than others. For instance, the percentages of agreement we obtained when evaluating LLM-generated explanations are likely to become outdated as models improve. However, the characteristics that developers value in an explanation, such as clarity, specificity and contextual relevance, are likely to remain important.

Other findings may change in nature. For example, we observed that pipeline maintenance was concentrated among a small number of developers. If agents start writing those changes, that concentration might shift toward the developers responsible for reviewing and approving them. That’s something I would like to investigate empirically.

**What is the theoretical contribution of your dissertation beyond GitHub Actions?**

I would describe my dissertation primarily as an empirical contribution. However, I think several of the findings can inform more general propositions about software automation. For instance, automation can redistribute human effort across different activities. In our case, automating integration tasks introduced maintenance activities associated with the automation itself. Another proposition concerns the relationship between the information available during execution and our ability to explain failures. Both propositions could be investigated independently of GitHub Actions.

**How would you make your thesis statement falsifiable?**

I agree that my thesis statement is quite broad. If I were to formulate it again, I would probably introduce more specific propositions that could be tested independently. For example, I could propose that developers who have access to execution context beyond the log are more accurate at identifying the causes of pipeline failures. We could test this through a controlled experiment comparing developers with and without access to that additional context. If we consistently observed no improvement, that would challenge the proposition.

**Would you expect your findings to generalize to GitLab CI or Jenkins?**

I would expect some of the underlying phenomena to generalize. Pipeline maintenance, debugging and third-party dependencies are present across different CI platforms. In fact, some of our findings about workflow maintenance are consistent with previous research on build systems and infrastructure as code. However, I wouldn’t expect the exact frequencies or distributions to be the same. Differences in execution environments, configuration mechanisms and development practices could influence the results. A cross-platform replication would be necessary to establish that.

# 2. AI agents and the future of CI

**Why did you consider agentic automation a fourth dimension if it affects the other three?**

I think that’s a fair observation. I presented agentic automation as a fourth dimension because it introduces an additional object of study, namely the delegation of software engineering decisions through natural-language instructions. However, conceptually, I see it as a cross-cutting dimension. It changes what developers maintain, what information they need to understand executions and how they manage security risks. That’s precisely why I revisited the first three dimensions when discussing agentic workflows.

**How does the role of CI change when AI agents generate most of the code?**

I think CI becomes even more important as a verification mechanism. If agents increase the volume and frequency of software changes, developers may become more dependent on automated checks to decide which changes they can accept. This raises questions about execution costs, flaky tests, feedback time and the reliability of those checks. It also becomes particularly interesting when agents can modify the verification mechanisms themselves. These are implications of my research that I haven’t evaluated empirically yet.

**Why didn’t you investigate AI-generated code directly in your dissertation?**

When I started this research, the widespread use of autonomous coding agents was still emerging. The original studies focused on the challenges developers experienced when working with CI automation. As the technology evolved, I became interested in understanding how these challenges might change. That motivated the work on GitHub Agentic Workflows. Looking back, I think studying CI as a verification mechanism for AI-generated code would have been a valuable extension of the dissertation.

# 3. Evolution and maintenance

**You describe the hidden costs of automation. How expensive is pipeline maintenance, really?**

Our study doesn’t provide a direct estimate of maintenance costs in terms of time or money. What we measured was maintenance activity, including the frequency of changes, the types of modifications and the developers involved. At the project level, this activity is relatively modest compared with production code maintenance. However, fewer than 5% of contributors were involved in modifying workflow files. I think the interesting question is how much effort this represents for those particular developers. Answering that would require additional evidence about the time they spend diagnosing, modifying and validating workflows.

**Why do you claim that pipelines co-evolve with production and test code when most changes occur independently?**

I would qualify that conclusion. What we observed was weak coupling at the commit level. However, our qualitative analysis identified situations in which workflow modifications were related to changes in dependencies, build configurations and testing activities. The limitation is that a commit is a relatively narrow unit of analysis. A developer might introduce a production change today and modify the pipeline tomorrow. Analyzing pull requests or temporal windows would give us a better understanding of those relationships.

**How would you validate that sticky commits actually represent trial-and-error debugging?**

The current definition identifies candidates for trial-and-error debugging. To validate them, I would connect consecutive workflow commits with their corresponding execution histories. I would look for sequences in which a developer introduces a change, observes a failure, makes a small correction and executes the workflow again. I would then manually validate a sample of those sequences and, ideally, discuss them with the developers involved. That would help distinguish debugging from other activities that also produce consecutive commits.

**Why didn’t you use EGAD in your subsequent empirical studies?**

EGAD was primarily designed to support interactive exploration of workflow specifications and their histories. The later empirical studies involved large-scale data extraction, statistical analysis and specialized security analysis tools. However, I think there was an opportunity to integrate EGAD more closely into those studies, particularly during the exploratory and qualitative analyses. One contribution that carried over was the underlying modeling approach, which we subsequently adopted when developing Run-Visualizer.

# 4. Execution failures and LLMs

**How do you know that the explanations were correct and not simply convincing?**

We don’t know that with certainty. What we measured was perceived correctness. Participants assessed the explanations using the information available in the execution logs, but we didn’t establish an independent ground truth for each failure. A fluent explanation can certainly appear convincing even when it’s incorrect. A stronger evaluation would involve failures with confirmed causes, ideally validated by the developers who diagnosed and resolved them.

**Why didn’t you include a baseline?**

Our initial objective was to understand how developers perceived LLM-generated explanations and which characteristics they considered useful. For that reason, we designed an exploratory study. However, without a baseline, we cannot establish whether those explanations actually improve developers’ diagnostic performance. I would now compare developers working with the original logs, the platform’s standard explanations and LLM-generated explanations, measuring diagnostic accuracy and completion time.

**How can you claim that LLMs perform better with simpler failures?**

We observed that shorter logs received higher and more consistent ratings from participants. However, log length and failure complexity are different constructs. A short log can describe a complex failure, and a long log can describe a relatively simple one. I would therefore be more cautious with that conclusion. Establishing the relationship would require an independent characterization of failure complexity.

**How can you claim to support developers if neither EGAD nor Run-Visualizer has been evaluated with users?**

I think there are two aspects to this contribution. We identified specific information needs and developed working tools that address those needs. Through the exploratory showcases, we demonstrated that the tools can represent and connect information that developers would otherwise have to inspect separately. What remains to be established is whether these representations improve developers’ performance in practice. I consider that an important limitation and a necessary next step.

**How would you determine whether animation actually improves comprehension?**

I would compare two versions of Run-Visualizer that provide the same information and interactions, with animation enabled in one version and disabled in the other. Participants would perform tasks such as reconstructing execution sequences and locating failures. I would measure task accuracy, completion time and cognitive workload. It’s entirely possible that animation helps with some tasks and introduces unnecessary complexity in others.

# 5. Security risk assessment

**Would your approach have detected the changed-files supply-chain attack?**

Probably not. Our approach measures observable security findings in source code and known vulnerabilities in dependencies. The changed-files incident illustrates a different aspect of supply-chain security involving the compromise of a third-party component. I used that incident to motivate the importance of assessing third-party Actions. I wouldn’t claim that our approach could have prevented or detected that particular attack.

**How do you know that vulnerability-proneness reflects actual security risk?**

We defined vulnerability-proneness as an operational measure of observable vulnerability exposure. It captures distinct security findings in source code and known vulnerabilities in dependencies, weighted by severity. We haven’t validated the measure against actual security incidents or exploitability. Consequently, I would use it as an indicator for preliminary assessment. A longitudinal study relating vulnerability-proneness to subsequent confirmed security incidents would help establish its predictive validity.

**Why predict vulnerability-proneness when developers could simply run the analysis tools?**

If a developer is evaluating a single Action and has the resources to analyze it directly, I would recommend doing so. The potential value of prediction is during the initial screening of multiple alternatives, when developers need to decide where to invest their analysis effort. I also think that publishing the results of direct security analyses in Marketplace listings would be a particularly useful practical outcome. It could reduce the need for individual developers to repeat those analyses.

**Are you predicting vulnerability-proneness or simply repository size?**

Repository size was indeed the strongest predictor for source-code vulnerability-proneness. Because our measure is not normalized by size, larger repositories have more opportunities to contain distinct security findings. For dependency vulnerability-proneness, however, the strongest predictor was the time since the last push. To better understand the contribution of repository size, I would compare our models against a baseline using size alone and evaluate alternative measures normalized by code size or dependency count.

**If verified creators have 41% lower odds of dependency vulnerabilities, doesn’t that contradict your conclusion?**

It does qualify our conclusion. We found that Actions from verified creators had 41% lower odds of exhibiting at least one observable dependency vulnerability. However, we didn’t find a clear association for source-code vulnerabilities. So verification does provide some information, and its usefulness appears to depend on the component being assessed. I would also emphasize that this is an association. Our study doesn’t establish that verification itself reduces vulnerabilities.

# 6. Agentic automation and GHAW-H

**Why didn’t you use GHAW-H to test whether your earlier findings transfer to agentic workflows?**

My main objective at that stage was to establish an empirical basis for studying this emerging form of automation. Given the time available, I focused on constructing the dataset, documenting its structure and characterizing early adoption. However, I agree that even a preliminary analysis connecting the dataset to the earlier studies would have strengthened the chapter. One analysis I could have conducted is to examine whether changes to natural-language instructions coincide with changes to workflow permissions.

**What would be the first research question you would investigate with GHAW-H?**

I would investigate whether developers adjust the permissions granted to agents when they modify the tasks delegated to them. For example, suppose a developer initially asks an agent to identify and fix bugs. Later, the instructions are modified so that the agent only identifies and reports them. Does the workflow still grant permission to modify the source code? We could examine this by comparing successive versions of the instructions and their configurations. Determining whether those permissions are actually necessary would require additional analysis.

# 7. The question derived from your closing

**You asked which decisions should remain ours. What is your own answer?**

I think it depends on the consequences of the decision, how easily we can verify its outcome and whether we can reverse it. Personally, I would be comfortable delegating many routine maintenance activities to an agent. However, I would be much more cautious about delegating decisions that determine what constitutes acceptable software, which security risks we’re willing to accept or whether a change is ready to reach users.

Going back to my earlier example, I’m perfectly comfortable asking an agent to fix the parser. **I’m much less comfortable letting that same agent decide that nine records are good enough.** And I think that distinction between delegating a task and delegating the authority to redefine its outcome is particularly important for the future of software engineering.