# LLM Council Skill

## What is it for?
The LLM Council is an advanced AI skill based on Andrej Karpathy's LLM Council methodology. It is designed to help you make complex, high-stakes decisions where being wrong is expensive. Instead of getting a single, potentially biased, or one-dimensional AI response, the council routes your query through **five domain-matched AI advisors**. 

Each advisor thinks from a fundamentally different angle (e.g., The Contrarian, The First Principles Thinker, The Systems Thinker). They analyze the problem independently, anonymously peer-review each other's logic, and a "Chairman" AI synthesizes everything into a final verdict—highlighting where they agree, where they clash, and what everyone missed.

It is perfect for:
- **Product and Business Strategy:** (e.g., "Should I launch a $97 workshop or a $497 course?")
- **Technical and Architecture Decisions:** (e.g., "Should we refactor this ETL, use Airflow, or switch to Fivetran?")
- **Career or Personal Crossroads:** (e.g., "Should I take this senior role or stay with my current team?")
- **Any scenario** with genuine uncertainty and real stakes.

## How to use it
If you have this skill installed in your AI environment (such as Claude or an agentic platform), you can trigger it using specific phrases.

**Mandatory Triggers:**
Start your prompt with one of these phrases: 
- `council this`
- `run the council`
- `war room this`
- `pressure-test this`
- `stress-test this`
- `debate this`

*Example:* "Council this: We're debating whether to migrate our database to Postgres or stay on MongoDB..."

**Context Triggers:**
The council will also automatically run if you ask a question like "should I X or Y", "what would you do", or "is this the right move" **AND** provide at least 2+ sentences of context describing the situation, stakes, or constraints. 

**Steps of a Council Session:**
1. **Question Framing:** The AI extracts context and classifies the domain (Product, Career, Technical, etc.), then shows you the framed question for confirmation.
2. **The Council Convenes:** 5 distinct advisors (3 permanent anchors + 2 domain experts) analyze your problem independently.
3. **Peer Review:** The advisors anonymously review each other to identify the strongest arguments and the biggest blind spots.
4. **Synthesis:** A Chairman delivers the final verdict, providing a clear recommendation, one concrete next step, and the strongest counter-argument.
5. **Challenge:** You can challenge the verdict by replying `challenge this: [your specific objection]` to force the Chairman to address your constraints.

## How it can improve your development
In software development and engineering leadership, bad architectural or strategic decisions are incredibly costly to reverse. The LLM Council improves your development workflow by:

- **Preventing Echo Chambers:** You won't just get an AI that agrees with your proposed architecture. Advisors like "The Contrarian" or "The Devil's Advocate Engineer" will actively try to find flaws in your design before you write a single line of code.
- **Forcing Long-Term Thinking:** "The Systems Thinker" evaluates how your technical decision will look 18 months from now, focusing on coupling, reversibility, and architectural downstream effects.
- **Grounding in Reality:** "The Executor" and "Devil's Advocate Engineer" focus on operational reality—what breaks in production, what your team actually has the skills to maintain, and what the true migration timeline is.
- **Surfacing Blind Spots:** The "Gap Reviewer" specifically looks for assumptions that *everyone* missed—such as hidden maintenance costs, ecosystem lock-in, or edge cases.

By running complex technical and product decisions through the LLM Council, you save weeks of engineering time that might otherwise be spent building the wrong thing or using the wrong tools.
