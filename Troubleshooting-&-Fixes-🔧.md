<html>
<head>

</head>
<body>

<p class="p1">Your <span class="s1"><b>Troubleshooting &amp; Fixes</b></span> page looks great! It’s already <span class="s1"><b>clear and structured</b></span>, but if you want to refine it further, consider adding:</p>
<p class="p2"><span class="Apple-tab-span">	</span>1.<span class="Apple-tab-span">	</span><span class="s1"><b>More bugs we faced</b></span> (like labels not applying).</p>
<p class="p3"><span class="s2"><span class="Apple-tab-span">	</span>2.<span class="Apple-tab-span">	</span></span><b>A step-by-step debugging checklist</b><span class="s2">.</span></p>
<p class="p3"><span class="s2"><span class="Apple-tab-span">	</span>3.<span class="Apple-tab-span">	</span></span><b>A summary table for quick reference</b><span class="s2">.</span></p>
<p class="p4"><span class="s3"><hr></span></p>
<p class="p5"><b>🚀 Suggested Improvements</b><b></b></p>
<p class="p6"><br></p>
<p class="p7"><span class="s2">Here’s a </span><b>more polished and structured version</b><span class="s2"> of your Wiki page:</span></p>
<p class="p4"><span class="s3"><hr></span></p>
<p class="p8"><b>🛠 Troubleshooting &amp; Fixes 🔧</b><b></b></p>
<p class="p6"><br></p>
<p class="p1">This page documents common <span class="s1"><b>issues and fixes</b></span> when setting up the <span class="s1"><b>GitHub Issue Labeler workflow</b></span>.</p>
<p class="p4"><span class="s3"><hr></span></p>
<p class="p5"><b>🐞 Issues We Faced &amp; How We Fixed Them</b><b></b></p>
<p class="p6"><br></p>
<p class="p9"><b>1️⃣ GitHub Actions Did Not Automatically Download the Repo</b><b></b></p>
<p class="p6"><br></p>
<p class="p10"><b>🔍 Problem</b><b></b></p>
<p class="p11"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>The workflow failed with:</p>


<pre><code>Configuration file (path: .github/labeler.yml) does not exist locally</code></pre>


<p class="p1"><br></p>
<p class="p2"><span class="s1"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>GitHub Actions </span><b>does NOT automatically clone the repository</b><span class="s1"> into the runner.</span></p>
<p class="p1"><br></p>
<p class="p3"><b>✅ Solution</b><b></b></p>
<p class="p1"><br></p>
<p class="p4"><span class="s1">Added this step </span><b>before running the labeler</b><span class="s1">:</span></p>


<pre><code>    - name: Checkout Repository
      uses: actions/checkout@v4</code></pre>


<p class="p1"><span class="s1">💡 </span><b>Why?</b><span class="s1"> This ensures </span><b>GitHub Actions can access .github/labeler.yml</b><span class="s1">.</span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p3"><b>2️⃣ “enable-versioned-regex” is Required</b><b></b></p>
<p class="p4"><br></p>
<p class="p5"><b>🔍 Problem</b><b></b></p>
<p class="p6"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>The workflow failed with:</p>


<pre><code>Error: Input required and not supplied: enable-versioned-regex</code></pre>


<p class="p1"><br></p>
<p class="p2"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>The labeler <span class="s1"><b>requires this input</b></span>, even if versioning isn’t used.</p>
<p class="p1"><br></p>
<p class="p3"><b>✅ Solution</b><b></b></p>
<p class="p1"><br></p>
<p class="p4">Explicitly set:</p>


<pre><code>    enable-versioned-regex: 0</code></pre>


<p class="p1"><span class="s1">💡 </span><b>Why?</b><span class="s1"> This tells GitHub to </span><b>disable versioning</b><span class="s1"> and </span><b>always use .github/labeler.yml</b><span class="s1">.</span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p3"><b>3️⃣ Labels Were Not Applied</b><b></b></p>
<p class="p4"><br></p>
<p class="p5"><b>🔍 Problem</b><b></b></p>
<p class="p6"><span class="s1"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>The workflow </span><b>ran successfully</b><span class="s1">, but </span><b>no labels were applied</b><span class="s1">.</span></p>
<p class="p4"><br></p>
<p class="p5"><b>Possible Causes &amp; Fixes</b></p>



Cause | Fix
-- | --
Issue content didn’t match labeler.yml rules | Ensure the issue contains matching keywords (e.g., "bug" for the "bug" label).
Labels didn’t exist in the repo | Manually create them in GitHub Issues → Labels.
Title was ignored | Added include-title: 1 in the workflow.




<p class="p1"><span class="s1">✅ </span><b>With these fixes, our issue labeler now works perfectly!</b><span class="s1"> 🚀</span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p3"><b>📌 Next Steps</b><b></b></p>
<p class="p4"><br></p>
<p class="p5">Would you like me to turn this into a <span class="s3"><b>Markdown file (troubleshooting.md)</b></span> for your repository? 📄🚀</p>

</body>
</html>