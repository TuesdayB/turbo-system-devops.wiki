While working on the comments system, I stumbled upon this error several times.

The typical cause of this error is that the 'array' you're trying to pass in is not actually an array. It might be null, or a simple one-item variable, or maybe something else, but it's definitely not an array. 
Here's the particular section of code that kept throwing this error:
```
        commentViewer.innerHTML = comments.map(comment => `
            <div class="card mb-2">
                <div class="card-body d-flex justify-content-between align-items-center">
                    <div>
                        ${comment.postedBy ? `<small class="text-muted">${comment.postedBy}` : ''} - ${new Date(comment.postedAt).toLocaleString()}</small>
                        <p>${comment.commentBody}</p>
                    </div>
                    <div>
                        <button id="editComment" class="edit-btn btn-sm"
                        data-comment-id=${comment._id}
                        data-comment-body='${comment.commentBody}'
                        data-comment-user='${comment.postedBy}'
                        ${(username === comment.postedBy) ? '' : 'hidden'}>Edit</button>

                        <button id="deleteComment" class="delete-btn btn-sm"
                        data-id=${comment._id}
                        data-body='${comment.commentBody}' 
                        data-user='${comment.postedBy}'
                        ${(hasAdmin || (username === comment.postedBy)) ? '' : 'hidden'}>Delete</button>
                    </div>
                </div>
            </div>
        `).join('');
```
I spent a while doing a lot of little tweaks; swapping out the quote marks, combing through my punctuation, messing with the logic statements, and so on. I was trying to work on the compacted 'if' statements inside this section of code (`${(hasAdmin || (username === comment.postedBy)) ? '' : 'hidden'}`), and so thought that the error had occurred there. This map format had worked just fine for other components of the project after all, the parts I hadn't touched should still be okay.
As it turns out, the problem was actually in the API endpoint in `app.mjs`:
```
const pageComments = await db.collection('comments').find({ pageId: pageId }).toArray();
```
I was missing that tiny extra component at the end: `toArray()`. Needless to say, I needed to take a break after that.